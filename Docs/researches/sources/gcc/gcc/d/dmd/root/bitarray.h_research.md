# Research: sources/gcc/gcc/d/dmd/root/bitarray.h

## Purpose
Defines a minimal heap-backed bit-array holder used by the front-end.

## Important APIs/data structures
`BitArray` contains `len` and `ptr`, initializes them to zero/null, frees `ptr` in the destructor, and forbids copying through a private copy constructor.

## Control flow
This header only provides lifetime scaffolding. Other code is expected to allocate and fill `ptr`, update `len`, and rely on destructor cleanup later.

## Dependencies
Depends on `dsystem.h` for `d_size_t` and `rmem.h` for `mem.xfree`.

## Integration points
Acts as a low-level storage object for passes that need compact boolean sets. It complements `root/array.h` but is even thinner and more specialized.

## Risks
There are no bounds-checked accessors or ownership helpers here, so all correctness depends on external code managing allocation size and indexing safely.

## Test/build signals
Build signal is trivial. Functional signals come from external users correctly allocating/freeing the buffer without leaks or invalid access.
