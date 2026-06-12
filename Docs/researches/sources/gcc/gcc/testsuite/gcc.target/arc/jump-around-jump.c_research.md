# Research: sources/gcc/gcc/testsuite/gcc.target/arc/jump-around-jump.c

## Purpose
This file is a focused ARC backend regression. Top comment context: This caused an ICE in arc_ifcvt when the 1->3 state change was not implemented for TYPE_UNCOND_BRANCH in arc_ccfsm_post_advance..

## Important APIs/data structures
Named functions or wrappers include int, void, rtc_time_to_tm, rtc_class_open, rtc_class_close, rtc_set_time, rtc_set_ntp_time. Typedef surface includes __kernel_long_t, __kernel_time_t. User-defined aggregates mentioned in the file are timespec, module, device, rtc_time, rtc_wkalrm, rtc_class_ops, seq_file, rtc_device, mutex, cdev, and 7 more. File-scope objects that shape the test include __kernel_long_t, __kernel_time_t, module.

## Control flow
The file keeps control flow minimal: 3 conditional branch(es). That reduction is deliberate so GCC's combine, vector, addressing, or prologue/epilogue logic is the only meaningful variable under test.

## Dependencies
The file depends on the GCC DejaGnu testsuite contract through `dg-do`, `dg-options`, skip rules, and `dg-final` result checks.

## Integration points
Integration is between reduced ARC-specific C or assembly patterns and the backend passes responsible for combines, hazards, instruction length, and subtarget feature selection.

## Risks
The main risk is backend drift: GCC can still compile the file while selecting a slower, illegal, or semantically wrong instruction form for one narrow target case. ARC hazard, branch, and compact-encoding tests are particularly vulnerable to scheduler or combine regressions.

## Test/build signals
`dg-do`: compile. `dg-options`: "-Os -mlock -mswape -fno-reorder-blocks". Primary signal: compile or assemble success plus the exact `scan-assembler` or diagnostic expectations embedded in the file.
