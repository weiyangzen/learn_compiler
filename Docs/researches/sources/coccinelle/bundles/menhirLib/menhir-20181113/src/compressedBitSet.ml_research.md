# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/compressedBitSet.ml

## Purpose
This module implements a sparse integer set as an ordered list of machine-word bitfields, optimizing for sparse occupancy while still supporting standard set operations.

## Important APIs/Data Structures
- `type t = N | C of int * int * t` stores a base address, bitfield, and tail.
- `word_size = Sys.word_size - 1` determines the bit chunk width.
- Standard set operations are implemented: `empty`, `add`, `remove`, `fold`, `iter`, `subset`, `union`, `inter`, `choose`, `compare`, `equal`, `disjoint`, and membership/cardinality helpers.

## Control Flow
Operations navigate the sorted linked structure by comparing word-aligned addresses. `add` and `remove` update or splice cells structurally while preserving sharing when possible. `fold` scans each bitfield one bit at a time and delegates over the tail. `subset`, `union`, `inter`, and `disjoint` work by synchronized traversal over aligned cells.

## Dependencies
It relies only on OCaml integers and standard recursion. The `.mli` constrains it to satisfy `GSet.S`.

## Integration Points
This is an alternative set implementation for int domains inside Menhir analyses where balanced trees would be heavier than sparse packed words.

## Risks
The implementation uses signed OCaml ints and assumes element indices are nonnegative. Extremely dense or very large indices can make the sparse representation less attractive. `choose` raises `Not_found` on empty sets, matching set-library conventions but requiring caller care.

## Test/Build Signals
Regression tests should cover structural sharing on no-op adds/removes, subset/union/intersection laws, singleton detection, `elements` ordering, and behavior around word-boundary indices.
