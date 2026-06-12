# Research: sources/gcc/gcc/testsuite/c-c++-common/Waddress-of-packed-member-2.c

## Purpose
This test extends packed-member warning coverage to nested structs containing arrays and deeper pointer indirections, checking which derived addresses should be considered potentially unaligned.

## Important APIs/data structures
- `struct r` contains one- and two-dimensional integer arrays plus a four-level pointer field.
- `struct s` is packed as a whole, embedding `struct r p`.
- `struct t` packs only member `p`, while member `u` remains unpacked.
- `foo()` contains annotated assignments using array decay, explicit element addresses, dereference/address combinations, and deep pointer dereferences.

## Control flow
The function evaluates many pointer-producing expressions. GCC should warn for addresses derived from the packed `p` members in `s0` and `t0`, but not for corresponding accesses through the unpacked `u` member or for dereferencing stored pointer members like `i4`.

## Dependencies
The test depends on packed-layout diagnostics, target default packing behavior, and the testsuite harness. No library support is required.

## Integration points
It complements the first packed-member test by separating whole-struct packing from per-member packing and by checking that array decay and dereference simplification preserve warning intent.

## Risks
Nested aggregate layout analysis is easy to get wrong, especially when array decay or `&*`/`*&` simplifications are involved. The test also guards against over-warning on unpacked members and on pointers loaded from packed storage rather than derived from packed field addresses.

## Test/build signals
The signal is compile-time diagnostic matching: warnings must appear for packed-array-derived addresses and stay absent for the unpacked `u` member and pointer-member dereference cases.
