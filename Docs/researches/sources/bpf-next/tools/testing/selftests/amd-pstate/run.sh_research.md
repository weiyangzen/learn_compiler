# Research: sources/bpf-next/tools/testing/selftests/amd-pstate/run.sh

Source group: `group-004573-6df9a1b3252d`
Grouped report: `Docs/researches/groups/group-004573-6df9a1b3252d_research.md`

## `sources/bpf-next/tools/testing/selftests/amd-pstate/run.sh`
Purpose: main orchestrator for AMD P-state selftests. Important symbols are environment defaults (`FUNC`, `OUTFILE*`, `TIME_LIMIT`, `LOOP_TIMES`, `COMPARATIVE_TEST`), helper functions for governor switching/backup, prerequisite checks, argument parsing, and dispatch to `amd_pstate_basic/tbench/gitsource/all`. Integration role: central control script that validates platform/driver requirements, manages cpufreq governor state, and runs the chosen workload suite; risks are mutable global state, shell word splitting, and a visible typo where diagnostics reference `COMPARISON_TEST` instead of `COMPARATIVE_TEST`. Study note: comparison mode only permits `tbench` or `gitsource`, and uses the current scaling driver name as the reported identity.
