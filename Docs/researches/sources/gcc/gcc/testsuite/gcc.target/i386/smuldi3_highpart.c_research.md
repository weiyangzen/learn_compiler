# Research: sources/gcc/gcc/testsuite/gcc.target/i386/smuldi3_highpart.c

## Purpose
This compile-only test checks high-part multiplication code generation for a signed 128-bit intermediate on targets with `int128` support.

## Important APIs/Data Structures
The central type is `ti_t`, declared as `__attribute__((mode(TI)))`. Function `foo` computes `((ti_t)x * 19065) >> 72`.

## Control Flow
There is no runtime logic beyond returning the shifted high part of the product. The key backend expectation is that GCC materializes the constant efficiently and avoids unnecessary moves. Final scans require one `movl $19065, %eax` and exactly one `movq`.

## Dependencies
It depends on target support for `__int128`-equivalent TI mode arithmetic and x86 code generation for widened multiply/shift sequences.

## Integration Points
This is a backend instruction-selection regression around constant multiplication and extraction of upper bits from a widened product.

## Risks
The test is tightly tied to one preferred assembly shape. A different but equally efficient lowering could fail the exact scans.

## Test/Build Signals
Success is compile-only with the required `movl` constant load and a single `movq` in assembly.
