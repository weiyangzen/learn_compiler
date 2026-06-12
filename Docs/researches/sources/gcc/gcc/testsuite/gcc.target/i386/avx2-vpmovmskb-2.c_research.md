# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx2-vpmovmskb-2.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx2-vpmovmskb-2.c` is a compile-only AVX2 intrinsic/code-generation test for vpmovmskb 2. It verifies that GCC lowers the source pattern to the intended x86 instruction forms.

## Important APIs/Data Structures
- Defined functions: `avx2_test`.
- Builtins or intrinsics under test: `_mm256_set_epi8`, `_mm256_movemask_epi8`.

## Control Flow
The file is structured as small, mostly straight-line helpers (`avx2_test`). Each helper isolates one operand width, mask form, or register constraint so the backend behavior can be checked with focused DejaGnu assertions.

## Dependencies
Included headers: `"avx2-check.h"`. Direct compile options: `"-mavx2 -O2"`.

## Integration Points
The primary integration point is GCC's i386 backend: builtin expansion, vector type lowering, register allocation, and instruction selection for AVX2. It also composes with local testsuite helpers such as `"avx2-check.h"`. The final assertions are wired through `dg-final` assembly scans, so mnemonic spelling and operand ordering remain part of the contract.

## Risks
Instruction-selection tests are brittle when combine, reload, register allocation, or assembler pretty-printing changes.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-mavx2 -O2"`.
- `dg-final` and related checks: 1 parsed final directives; 1 raw assembler scans; 0 counted assembler scans; 0 negative assembler scans; 0 raw tree-dump scans; 0 counted tree-dump scans; 0 negative tree-dump scans; 0 raw RTL scans; 0 counted RTL scans; 0 negative RTL scans; 0 function-body regex checks.
