# Research: sources/gcc/gcc/d/dmd/root/array.h

## Purpose
Implements the front-end's simple growable array container with small-buffer optimization and manual memory management.

## Important APIs/data structures
Template `Array<TYPE>` stores `length`, backing `DArray<TYPE> data`, and one-element inline storage `smallarray`. Core operations are `push`, `append`, `reserve`, `remove`, `insert`, `setDim`, `find`, `contains`, `copy`, `shift`, `zero`, `pop`, `tdata`, `operator[]`, and `toChars`.

## Control flow
Arrays start empty, grow through `reserve`, and switch from inline storage to heap allocation when capacity exceeds `SMALLARRAYCAP`. Mutation helpers update `length` and move memory manually with `memcpy`/`memmove`. Destruction frees heap storage if the inline buffer is not active.

## Dependencies
Depends on `dsystem.h` and `rmem.h` for platform types and allocator operations.

## Integration points
Used widely through typedefs like `Strings` in `filename.h` and likely by many AST container aliases in `arraytypes.h`. It is a foundational utility beneath modules, identifiers, imports, and declarations.

## Risks
This is a non-copyable, manually managed container with raw memory movement, so element types must tolerate bitwise relocation. Capacity and length are distinct from `data.length`, and zero-initialized misuse is explicitly worked around, which indicates fragile lifetime assumptions.

## Test/build signals
Signals include correct push/insert/remove behavior, absence of leaks/double-frees, and stable inline-to-heap transitions under common AST/container workloads.
