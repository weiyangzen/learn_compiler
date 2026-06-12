# Research: sources/gcc/gcc/testsuite/gcc.dg/sms-10.c

## Purpose
Covers swing modulo scheduling regressions, usually by feeding the scheduler loops whose dataflow once miscompiled or crashed.

## Important APIs/Data Structures
Defined functions: REG_N_SETS, main. Named aggregates struct regstat_n_sets_and_refs_t, struct df_reg_info, struct df_d; typedefs size_t. Relevant file-scope state includes typedef __SIZE_TYPE__ size_t; struct regstat_n_sets_and_refs_t *regstat_n_sets_and_refs; struct df_d *df.

## Control Flow
Execution funnels through `main` and reaches the checked condition through the helper routines or direct expressions in this file. The visible shape includes loop constructs (4 for) and 1 conditional checks.

## Dependencies
Dependencies are light: the test mostly relies on GCC builtins, extern declarations, and DejaGnu directives.

## Integration Points
Integration is through standard DejaGnu compile/link/run expectations attached directly to this source.

## Risks
The test fails hard on behavioral drift, so even a narrow code-generation change turns into an immediate runtime abort.

## Test/Build Signals
dg-do expects `run`. Key options: `-O2 -fmodulo-sched -fmodulo-sched-allow-regmoves -fdump-rtl-sms`.
