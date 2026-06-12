# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/unionFind.ml

## Purpose
Provides a classic mutable union-find/disjoint-set implementation for equivalence classes with a per-class descriptor.

## Important APIs/Data Structures
- `'a point` stores a mutable `link`.
- `'a link = Info of 'a info | Link of 'a point` distinguishes representatives from parent links.
- `'a info` carries `weight` and mutable `descriptor`.
- Public operations are `fresh`, `get`, `set`, `union`, and `equivalent`.

## Control Flow
`repr` follows parent links recursively and performs path compression on the way back. `union` first normalizes both operands to representatives, then merges by weight so smaller classes point to larger ones, while preserving the second argument's descriptor semantics.

## Dependencies
This file is self-contained apart from the OCaml runtime. It implements the abstraction described in the companion interface.

## Integration Points
Compiler analyses can use `point` values to maintain unification-like equivalence classes and attach metadata to each class through descriptors. `set` enables descriptor refinement after unions.

## Risks
All correctness relies on the internal graph staying acyclic and only representatives holding `Info`. Descriptor choice during `union` is asymmetric, so callers must understand that `point2`'s descriptor wins.

## Test/Build Signals
No direct tests are present here. Because the module is small and pure-OCaml, likely failure modes are wrong equivalence results or descriptor propagation bugs exposed by users of the abstraction.
