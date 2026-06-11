# Research: sources/bpf-next/tools/testing/selftests/resctrl/mba_test.c

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/resctrl/mba_test.c`
Purpose: validates Memory Bandwidth Allocation by stepping allocation percentages from 10% to 100% and comparing IMC-derived bandwidth against resctrl-reported bandwidth.

Important symbols/configuration: `ALLOCATION_MIN=10`, `ALLOCATION_MAX=100`, `ALLOCATION_STEP=10`, `NUM_OF_RUNS=5`, `MAX_DIFF_PERCENT=8`, result file `result_mba`. `mba_setup()` advances schemata every five runs; `show_mba_info()` averages per allocation bucket and skips low-bandwidth samples under `THROTTLE_THRESHOLD`.

Dependencies/integration: relies on `initialize_read_mem_bw_imc()`, `initialize_mem_bw_resctrl()`, `measure_read_mem_bw()`, and `resctrl_val()`. Exported as `mba_test`, vendor-limited to Intel.

Risks: static variables inside `mba_setup()` retain state across calls, so the callback is not reentrant and assumes one test instance per process lifetime. The comments say “100 to 10%”, but allocation starts at 10 and increments upward.

Study notes: the visible policy is tolerant of noisy low-bandwidth conditions by dropping them from pass/fail evaluation.
