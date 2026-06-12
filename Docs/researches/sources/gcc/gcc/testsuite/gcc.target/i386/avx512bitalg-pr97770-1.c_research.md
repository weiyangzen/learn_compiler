# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx512bitalg-pr97770-1.c

## Purpose
PR target/97770. In context, `sources/gcc/gcc/testsuite/gcc.target/i386/avx512bitalg-pr97770-1.c` is a AVX-512BITALG GCC i386 testsuite intrinsic case.

## Important APIs/Data Structures
- Defined functions: `popcountb_128`, `popcountw_128`, `popcountb_256`, `popcountw_256`, `popcountb_512`, `popcountw_512`.
- Builtins or intrinsics under test: `__builtin_popcount`.

## Control Flow
The file is structured as small, mostly straight-line helpers (`popcountb_128`, `popcountw_128`, `popcountb_256`, `popcountw_256`, `popcountb_512`, `popcountw_512`). Each helper isolates one operand width, mask form, or register constraint so the backend behavior can be checked with focused DejaGnu assertions.

## Dependencies
Included headers: `<immintrin.h>`. Direct compile options: `"-O2 -march=icelake-server -mprefer-vector-width=512"`.

## Integration Points
The primary integration point is GCC's i386 backend: builtin expansion, vector type lowering, register allocation, and instruction selection for AVX-512BITALG. The final assertions are wired through `dg-final` assembly scans, so mnemonic spelling and operand ordering remain part of the contract.

## Risks
Instruction-selection tests are brittle when combine, reload, register allocation, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -march=icelake-server -mprefer-vector-width=512"`.
- `dg-final` and related checks: 6 parsed final directives; 0 raw assembler scans; 6 counted assembler scans; 0 negative assembler scans; 0 raw tree-dump scans; 0 counted tree-dump scans; 0 negative tree-dump scans; 0 raw RTL scans; 0 counted RTL scans; 0 negative RTL scans; 0 function-body regex checks.
