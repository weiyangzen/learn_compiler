# Research: sources/bpf-next/tools/testing/selftests/resctrl/mbm_test.c

Source group: `group-004664-696fda081530`
Grouped report: `Docs/researches/groups/group-004664-696fda081530_research.md`

## `sources/bpf-next/tools/testing/selftests/resctrl/mbm_test.c`
Purpose: validates MBM by comparing resctrl-reported local memory bandwidth against IMC/perf-derived measurements over repeated one-second windows.

Important symbols/configuration: `NUM_OF_RUNS=5`, `MAX_DIFF_PERCENT=8`, result file `result_mbm`. `mbm_setup()` optionally writes MB schemata `100` on the first run when the MB resource exists.

Dependencies/integration: uses the same callback-driven `resctrl_val()` infrastructure as MBA/CMT and the same IMC/resctrl measurement path from `resctrl_val.c`. Exported as `mbm_test`, also Intel-specific.

Risks: result parsing assumes exact field ordering in the output file (`token_array[5]` and `[3]`). There is no explicit guard against division by zero in `show_bw_info()` if `avg_bw_imc` unexpectedly becomes zero.

Study notes: MBM is simpler than MBA because there is no stepped policy sweep; it mostly checks agreement between two measurement planes.
