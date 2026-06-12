# Research: sources/gcc/gcc/testsuite/gcc.target/sparc/overflow-4.c

## Purpose
This SPARC overflow test checks how GCC lowers `__builtin_*_overflow` operations to condition-code-producing arithmetic and overflow-detect branches or carry chains.

## Important APIs/Data Structures
Functions under test: `my_uadd_overflow`, `my_usub_overflow`, `my_uneg_overflow`, `my_add_overflow`, `my_sub_overflow`, `my_neg_overflow`. Compiler builtins: `__builtin_add_overflow`, `__builtin_sub_overflow`. Target intrinsics/macros: `_builtin_add_overflow()`, `_builtin_sub_overflow()`. Headers or helper sources: `stdbool.h`, `stdint.h`.

## Control Flow
Each helper wraps one overflow builtin and returns the builtin boolean flag after storing the arithmetic result through an out-parameter. In the runtime regression variant, `main()` invokes the helper on an overflowing case and aborts if GCC fails to report overflow.

## Dependencies
Source-level dependencies: `stdbool.h`, `stdint.h`. Effective-target requirements: `lp64`. Key compiler options: `-O -fno-pie -mno-vis3 -mno-vis4`.

## Integration Points
Harness mode: `compile `. Integration point: the file participates directly in the GCC target testsuite, where DejaGnu compiles or runs it and interprets the final scan directives against generated artifacts.

## Risks
The test is strongly tied to exact instruction selection, so benign backend refactors or alternate but correct code sequences may require updating scan patterns.

## Test/Build Signals
`addcc\t%` must appear 2 time(s). `subcc\t%` must appear 4 time(s). `movlu\t%` must appear 1 time(s). `blu|bgeu` must appear 2 time(s). `bvs|bvc` must appear 3 time(s). Assembly must not contain `cmp\t%`. Primary build flags: `-O -fno-pie -mno-vis3 -mno-vis4`. Target gating: `lp64`.
