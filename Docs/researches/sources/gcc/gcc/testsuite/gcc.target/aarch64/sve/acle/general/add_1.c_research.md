# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/general/add_1.c

## Purpose
This optimization test checks that repeated uses of `svadd_m` are represented efficiently after GCC's tree optimizations. It is not about source-level diagnostics; it is about whether the mid-end keeps the intrinsic semantics without redundant builtins.

## Important APIs/Data Structures
Primary ACLE entry points are `svadd_m`. Key data shapes are `svint8_t`, `svbool_t`. Local test wrappers are `foo`. Harness directives include `dg-do`, `dg-options`.

## Control Flow
The only executable path stores the same intrinsic result twice. The test relies on optimization to collapse the duplicated representation in the optimized tree dump rather than on observable branching behavior.

## Dependencies
Header dependency: `arm_sve.h`. Target/option requirements: `-O2 -fdump-tree-optimized`. Testsuite harness directives drive compile mode, optimization level, and expected diagnostics or output checks.

## Integration Points
The test sits on the boundary between the Arm ACLE headers and the AArch64 backend instruction selector.. The integration point is the optimized GIMPLE dump rather than final assembly.

## Risks
Backend codegen tests are sensitive to instruction selection and to benign optimizer rewrites that still preserve semantics.

## Test/Build Signals
Build mode is `dg-do compile `. Options/feature flags are pinned explicitly by the file directives. Additional final checks look for `svadd_s8_m|svadd_m`.
