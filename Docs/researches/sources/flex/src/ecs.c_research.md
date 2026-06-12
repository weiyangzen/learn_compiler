# Research: sources/flex/src/ecs.c

## Purpose
This file implements equivalence-class transformations for input characters. Flex uses these routines to compress the scanner alphabet by grouping characters with identical transition behavior.

## Important APIs/data structures
- Entry points: `ccl2ecl`, `cre8ecs`, `mkeccl`, and `mkechar`.
- Operates on forward/back linked-list arrays `fwd[]` and `bck[]`, plus global `ecgroup` and character-class tables.

## Control flow
- `ccl2ecl()` rewrites character-class members from raw characters to their equivalence-class representatives.
- `cre8ecs()` walks linked lists of equivalent symbols and assigns final class numbers.
- `mkeccl()` refines classes using a character class membership set, splitting old classes into new ones where necessary.
- `mkechar()` isolates one character from a larger equivalence class.

## Dependencies
- Depends on `flexdef.h` globals and constants like `CSIZE` and `NIL`.

## Integration points
- Consumes character classes produced by `ccl.c`.
- Supplies compressed alphabet mappings used heavily by `dfa.c` and table generation.

## Risks
- Linked-list encoding in arrays is compact but hard to reason about and easy to break with indexing mistakes.
- `mkeccl()` uses a static flags array sized to `CSIZE`, so changes to alphabet assumptions would need careful auditing.

## Test/build signals
- The presence of both coarse class creation and single-character splitting shows this layer is essential to balancing compression and correctness.
