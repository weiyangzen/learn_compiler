# Research: sources/gcc/gcc/testsuite/gcc.target/i386/avx256_avoid_vec_perm.c

## Purpose
`sources/gcc/gcc/testsuite/gcc.target/i386/avx256_avoid_vec_perm.c` is a vectorizer-facing AVX2 GCC i386 test for avoid vec perm. It uses loop or mask patterns plus dump/assembly checks to pin down vector lowering decisions.

## Important APIs/Data Structures
- Defined functions: `foo`.
- GCC attributes that affect semantics or codegen: `noinline`.

## Control Flow
The file is structured as small, mostly straight-line helpers (`foo`). Each helper isolates one operand width, mask form, or register constraint so the backend behavior can be checked with focused DejaGnu assertions.

## Dependencies
Direct compile options: `"-O2 -march=sierraforest -fdump-tree-vect-details"`.

## Integration Points
The primary integration point is GCC's i386 backend: builtin expansion, vector type lowering, register allocation, and instruction selection for AVX2. Some expectations integrate with internal optimization dumps, so pass names and dump phrasing also matter to test stability.

## Risks
Vectorizer dump checks are sensitive to pass wording, basic-block reshaping, and heuristic changes that preserve correctness but alter internal traces. Attribute-driven behavior can regress either in parsing or in backend honor of the attribute contract.

## Test/Build Signals
- `dg-do`: `compile`.
- `dg-options`: `"-O2 -march=sierraforest -fdump-tree-vect-details"`.
- `dg-final` and related checks: 1 parsed final directives; 0 raw assembler scans; 0 counted assembler scans; 0 negative assembler scans; 1 raw tree-dump scans; 0 counted tree-dump scans; 0 negative tree-dump scans; 0 raw RTL scans; 0 counted RTL scans; 0 negative RTL scans; 0 function-body regex checks.
