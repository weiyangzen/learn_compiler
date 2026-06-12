# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx2-vect-mask-store-move1.c

## Purpose
Disabling epilogues until we find a better way to deal with scans. In context, `sources/gcc/gcc/testsuite/gcc.target/i386/avx2-vect-mask-store-move1.c` is a AVX2 GCC i386 testsuite vectorizer case.

## Important APIs/Data Structures
- Defined functions: `foo`, `init`, `avx2_test`.
- Preprocessor macros: `N`.
- GCC attributes that affect semantics or codegen: `noinline, noclone`.

## Control Flow
The file is structured as small, mostly straight-line helpers (`foo`, `init`, `avx2_test`). Each helper isolates one operand width, mask form, or register constraint so the backend behavior can be checked with focused DejaGnu assertions.

## Dependencies
Included headers: `"avx2-check.h"`. Direct compile options: `"-O3 -mavx2 -fdump-tree-vect-details"`. Extra injected options: `"--param vect-epilogues-nomask=0"`. Effective-target prerequisites: `avx2`.

## Integration Points
The primary integration point is GCC's i386 backend: builtin expansion, vector type lowering, register allocation, and instruction selection for AVX2. It also composes with local testsuite helpers such as `"avx2-check.h"`. Some expectations integrate with internal optimization dumps, so pass names and dump phrasing also matter to test stability.

## Risks
Vectorizer dump checks are sensitive to pass wording, basic-block reshaping, and heuristic changes that preserve correctness but alter internal traces. Attribute-driven behavior can regress either in parsing or in backend honor of the attribute contract.

## Test/Build Signals
- `dg-do`: `implicit compile`.
- `dg-options`: `"-O3 -mavx2 -fdump-tree-vect-details"`.
- `dg-additional-options`: `"--param vect-epilogues-nomask=0"`.
- `dg-require-effective-target`: `avx2`.
- `dg-final` and related checks: 1 parsed final directives; 0 raw assembler scans; 0 counted assembler scans; 0 negative assembler scans; 0 raw tree-dump scans; 1 counted tree-dump scans; 0 negative tree-dump scans; 0 raw RTL scans; 0 counted RTL scans; 0 negative RTL scans; 0 function-body regex checks.
