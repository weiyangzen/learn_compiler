# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/sat/sat_s_add_imm-1-i32.c

## Purpose
This compile-only test checks immediate-form signed saturating addition recognition for macro format 1. It instantiates two constant-add cases so GCC must canonicalize both immediates into the `.SAT_ADD` optimized form.

## Important APIs/Data Structures
The file depends on `sat_arith.h` and expands immediate helper macros such as DEF_SAT_S_ADD_IMM_FMT_1(0, int32_t, uint32_t, 10, INT32_MIN, INT32_MAX), DEF_SAT_S_ADD_IMM_FMT_1(1, int32_t, uint32_t, -1, INT32_MIN, INT32_MAX). There are no local runtime data structures; the generated functions are the entire test payload.

## Control Flow
Each macro expands to a helper that adds a fixed immediate and saturates to the signed min/max bounds supplied in the invocation. The test then relies on compiler optimization, not runtime execution, to validate that both helpers map to the saturating-add internal representation.

## Dependencies
The source depends on the immediate helper macros in `sat_arith.h` and on DejaGNU compile directives requesting an optimized tree dump on `rv64gc`. The constant immediates embedded in the macro invocations are part of the test contract because they probe canonicalization of different literal values.

## Integration Points
This file extends the scalar saturation suite from variable-variable add to variable-immediate add. Its integration point is still the GCC optimizer pipeline, but it covers a distinct front-end source shape that should fold to the same saturating semantic node.

## Risks
Immediate forms can regress independently from binary forms if constant folding or pattern matching changes. Since the test only counts `.SAT_ADD` occurrences, it would not detect a semantic problem that still happened to produce two saturating markers in the dump.

## Test/Build Signals
The file is compiled with `-fdump-tree-optimized` for `rv64gc` and requires exactly two `.SAT_ADD` matches, one per helper instantiation. It also scans the assembly to ensure no unexpected local labels remain. Relevant directives: /* { dg-do compile } */; /* { dg-final { scan-tree-dump-times ".SAT_ADD " 2 "optimized" } } */; /* { dg-final { scan-assembler-not "\.L\[0-9\]+" } } */.

