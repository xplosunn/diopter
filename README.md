# Diopter

Typed optics for Tenecs.

`diopter` focuses into immutable values so callers can read, replace, construct, and modify nested parts without repeating every sibling field at each update site.

## Core API

- `Lens<Record, Value>`
- `Optional<Whole, Part>`
- `Prism<Whole, Part>`
- `Traversal<Whole, Part>`
- `Iso<From, To>`

## Showcase

See `example_company.10x` for a canonical nested immutable update:

```tenecs
companyPeople
  ->lensAndThenTraversal(each<Person>())
  ->traversalAndThenLens(personContacts)
  ->traversalAndThenTraversal(each<Contact>())
  ->traversalAndThenPrism(emailContact())
  ->traversalAndThenIso(emailString())
```

It traverses every person in a company, traverses every contact, focuses only email contacts, unwraps the `Email` value, and updates the resulting strings while leaving phone contacts unchanged.

## Lens

A `Lens` focuses an always-present part of a record.

- `Field<Record, Value>`
- `lens(get, set)`
- `field(name, get)`
- `view(lens, record)`
- `set(lens, record, value)`
- `modify(lens, record, fn)`
- `compose(outer, inner)`
- `andThen(self, next)`
- `identity()`

### Object Builders

`object1` through `object8` derive field lenses from:

- the record constructor,
- a constructor for the lens bundle you want back,
- one `field(...)` descriptor per record field, in constructor order.

```tenecs
package example

import diopter.Lens
import diopter.field
import diopter.object2
import tenecs.int.plus

struct Profile(
  name: String,
  age: Int
)

struct ProfileLenses(
  name: Lens<Profile, String>,
  age: Lens<Profile, Int>
)

profileLenses := (): ProfileLenses => {
  object2(
    Profile,
    ProfileLenses,
    field("name", (profile: Profile) => profile.name),
    field("age", (profile: Profile) => profile.age)
  )
}

updated := profileLenses().age.modify(Profile("Ada", 36), (age) => {
  age->plus(1)
})
```

Without compiler support, Diopter cannot discover struct fields automatically. The `objectN` helpers keep the boilerplate to one ordered field list per record type.

## Optional

An `Optional` focuses a part that may be absent.

- `optional(preview, set)`
- `optionalPreview(optional, whole)`
- `optionalSet(optional, whole, value)`
- `optionalModify(optional, whole, fn)`
- `optionalFromLens(lens)`
- `lensAndThenOptional(lens, optional)`
- `optionalAndThenLens(optional, lens)`
- `optionalAndThenOptional(optional, optional)`

Missing focuses are left unchanged by `set` and `modify`.

## Prism

A `Prism` focuses one case of a union and can construct that case.

- `prism(preview, review)`
- `prismPreview(prism, whole)`
- `review(prism, part)`
- `prismModify(prism, whole, fn)`
- `prismToOptional(prism)`
- `prismAndThenPrism(prism, prism)`
- `prismAndThenLens(prism, lens)`
- `lensAndThenPrism(lens, prism)`
- `optionalAndThenPrism(optional, prism)`

## Traversal

A `Traversal` focuses zero or more parts.

- `traversal(toList, modify)`
- `traversalToList(traversal, whole)`
- `traversalModify(traversal, whole, fn)`
- `traversalSet(traversal, whole, value)`
- `traversalFromLens(lens)`
- `traversalFromOptional(optional)`
- `each()`
- `lensAndThenTraversal(lens, traversal)`
- `optionalAndThenTraversal(optional, traversal)`
- `prismAndThenTraversal(prism, traversal)`
- `traversalAndThenLens(traversal, lens)`
- `traversalAndThenOptional(traversal, optional)`
- `traversalAndThenPrism(traversal, prism)`
- `traversalAndThenTraversal(traversal, traversal)`

## Iso

An `Iso` converts losslessly between two representations.

- `iso(forward, backward)`
- `reverseIso(iso)`
- `isoModify(iso, value, fn)`
- `isoAndThenIso(iso, iso)`
- `isoToLens(iso)`
- `isoToOptional(iso)`
- `isoToPrism(iso)`
- `isoToTraversal(iso)`
- `lensAndThenIso(lens, iso)`
- `isoAndThenLens(iso, lens)`
- `optionalAndThenIso(optional, iso)`
- `prismAndThenIso(prism, iso)`
- `traversalAndThenIso(traversal, iso)`
