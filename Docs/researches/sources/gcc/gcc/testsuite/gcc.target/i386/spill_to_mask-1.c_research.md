# Research: sources/gcc/gcc/testsuite/gcc.target/i386/spill_to_mask-1.c

## Purpose
This compile-only AVX-512 regression stresses mask-register spill/reload behavior in a SHA-like scalar kernel over 32-bit data, ensuring GCC does not synthesize undesirable mask boolean instructions.

## Important APIs/Data Structures
The file defines integer typedefs, type-selection macros for `DTYPE`, byte-swap helpers, rotate macros `R`, `S0`, `S1`, and a large round macro `TT`. The main function is `foo(DTYPE in[16], DTYPE out[8], const DTYPE C[16])`.

## Control Flow
`foo` byte-swaps sixteen input words, loads eight state words from `out`, performs sixteen unrolled `TT` rounds, then adds the updated state back into `out`. Under `-march=skylake-avx512`, GCC's register allocator may use mask registers internally. The final scans allow `kmovd` but forbid `knot`, `kxor`, `kor`, and `kandn`.

## Dependencies
It is standalone C but depends on AVX-512-capable x86 code generation and the backend's spill strategy for mask registers.

## Integration Points
This is the shared base body for `spill_to_mask-2.c`, `-3.c`, and `-4.c`, which vary only the selected data width through preprocessor macros.

## Risks
The source is intentionally arithmetic-heavy to provoke backend behavior, not to model a complete algorithm. Because the checks are assembly-shape based, valid allocator changes can break the test.

## Test/Build Signals
Success is compile-only with `-march=skylake-avx512 -DDTYPE32`, optional `kmovd`, and no `knot`, `kxor`, `kor`, or `kandn` in assembly.
