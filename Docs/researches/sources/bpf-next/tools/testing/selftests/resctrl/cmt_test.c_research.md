# Research: sources/bpf-next/tools/testing/selftests/resctrl/cmt_test.c

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/resctrl/cmt_test.c`
Purpose: validates LLC occupancy reporting (CMT) by allocating a cache portion, running a fill-buffer workload, and comparing measured occupancy against expected cache span.

Important symbols/configuration: `NUM_OF_RUNS=5`, `MAX_DIFF=2000000`, `MAX_DIFF_PERCENT=15`, and `CON_MON_LCC_OCCUP_PATH` format the monitored file path. `cmt_init()` sets `llc_occup_path`; `cmt_setup()` drives a fixed five-run lifecycle; `cmt_measure()` sleeps one second before reading occupancy.

Dependencies/integration: uses the generic `resctrl_val()` driver with callbacks filled into `struct resctrl_val_param`. Exposes `cmt_test` into the master test list.

Risks: occupancy validation is simple average-vs-span thresholding and may be noisy on systems with SNC or other cache topology effects; the file even emits a specific SNC support warning. Path construction hardcodes `mon_L3_%02d`, so this is L3-specific.

Study notes: unlike CAT, CMT is pure monitor-side validation; schemata mask is fixed and the benchmark loop is driven by callback hooks.
