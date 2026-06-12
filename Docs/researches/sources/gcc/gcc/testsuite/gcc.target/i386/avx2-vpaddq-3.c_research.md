# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx2-vpaddq-3.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx2-vpaddq-3.c` is a runtime-oriented AVX2 GCC i386 regression or intrinsic test. It executes small helpers for vpaddq 3 under options such as `"-mavx2 -mno-prefer-avx128 -O2 -ftree-vectorize -mtune=generic -save-temps"`.

## Important APIs/Data Structures
- Preprocessor macros: `TYPE`, `BIN_OP`.

## Control Flow
The runtime path is shallow and deliberate: execution enters `the local test wrapper`, performs feature-gated setup, runs one or more straight-line helper routines, then compares results with scalar reference data or aborts on mismatch.

## Dependencies
Included headers: `"avx2-vpop-check.h"`. Direct compile options: `"-mavx2 -mno-prefer-avx128 -O2 -ftree-vectorize -mtune=generic -save-temps"`. Effective-target prerequisites: `avx2`.

## Integration Points
The primary integration point is GCC's i386 backend: builtin expansion, vector type lowering, register allocation, and instruction selection for AVX2. It also composes with local testsuite helpers such as `"avx2-vpop-check.h"`. The final assertions are wired through `dg-final` assembly scans, so mnemonic spelling and operand ordering remain part of the contract.

## Risks
Runtime cases depend on host feature probing and OS XSAVE support, so they can silently skip or fail for environment reasons unrelated to the targeted logic.

## Test/Build Signals
- `dg-do`: `run`.
- `dg-options`: `"-mavx2 -mno-prefer-avx128 -O2 -ftree-vectorize -mtune=generic -save-temps"`.
- `dg-require-effective-target`: `avx2`.
- `dg-final` and related checks: 1 parsed final directives; 0 raw assembler scans; 1 counted assembler scans; 0 negative assembler scans; 0 raw tree-dump scans; 0 counted tree-dump scans; 0 negative tree-dump scans; 0 raw RTL scans; 0 counted RTL scans; 0 negative RTL scans; 0 function-body regex checks.
