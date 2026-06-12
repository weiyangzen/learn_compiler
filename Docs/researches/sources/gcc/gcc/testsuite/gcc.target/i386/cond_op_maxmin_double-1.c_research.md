# Research: sources/gcc/gcc/testsuite/gcc.target/i386/cond_op_maxmin_double-1.c

## Purpose
This file is an optimizer idiom-recognition test for conditional operations on x86 vector-capable targets. It is checking that the front end plus middle end preserve patterns that become `.COND_*` internal operations in the optimized dump.

## Important APIs/Data Structures
- Macro-generated helper family: `foo_max`, `foo_min`
- Relevant attributes: `noipa,optimize ("Ofast"`
- Preprocessor surface: `NUM`, `TYPE`, `FN_MAX`, `FN_MIN`, `MAX`, `MIN`, `BIN`
- Key data structures: arrays `a[NUM]`

## Control Flow
Local executable flow is introduced through macro expansion rather than explicit function bodies in the raw source. The visible top-level invocations materialize helper routines `foo_max`, `foo_min` that implement the tested compare/select or arithmetic loops.

## Dependencies
- Compiler options: `-O2 -march=skylake-avx512 -fdump-tree-optimized`
- Key macros/config: `NUM`, `TYPE`, `FN_MAX`, `FN_MIN`, `MAX`, `MIN`, `BIN`

## Integration Points
- DejaGnu consumes the in-source `dg-*` directives to decide whether this file is compiled, run, skipped, or postprocessed by scan checks.
- Post-build validation is wired through `scan-tree-dump`, `scan-assembler-times` checks against assembly or optimizer dumps.

## Risks
- Exact mnemonic or function-body matching is brittle: harmless scheduling, register-allocation, or assembler-format changes can break the test.
- Tree-dump expectations are sensitive to internal pass naming and optimizer canonicalization, not just user-visible behavior.

## Test/Build Signals
- Harness mode: `compile`
- Primary options: `-O2 -march=skylake-avx512 -fdump-tree-optimized`
- Final checks: `/* { dg-final { scan-tree-dump ".COND_MAX" "optimized" } } */`; `/* { dg-final { scan-tree-dump ".COND_MIN" "optimized" } } */`; `/* { dg-final { scan-assembler-times "vmaxpd"  1 } } */`; `/* { dg-final { scan-assembler-times "vminpd"  1 } } */`
