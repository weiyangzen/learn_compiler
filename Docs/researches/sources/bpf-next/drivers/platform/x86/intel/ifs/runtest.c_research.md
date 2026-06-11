# Research: sources/bpf-next/drivers/platform/x86/intel/ifs/runtest.c

Source group: `group-003085-52ffbf5d548d`
Grouped report: `Docs/researches/groups/group-003085-52ffbf5d548d_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/ifs/runtest.c`
- Purpose: executes SAF, array BIST, and SBAF tests on a target core using synchronized sibling-thread MSR writes.
- Important symbols: `wait_for_sibling_cpu()`, `doscan()`, `ifs_test_core()`, `ifs_array_test_core()`, `ifs_sbaf_test_core()`, `do_core_test()`.
- Dependencies/integration: `stop_core_cpuslocked()`, tracepoints from `trace/events/intel_ifs.h`, MSR protocol defined in `ifs.h`.
- Risks/study notes: forward-progress heuristics and timeouts prevent infinite retry loops; only first SMT thread reports results; tests can leave status as `SCAN_NOT_TESTED` for many restartable hardware conditions.
