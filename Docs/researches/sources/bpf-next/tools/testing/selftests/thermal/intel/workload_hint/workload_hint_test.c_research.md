# Research: sources/bpf-next/tools/testing/selftests/thermal/intel/workload_hint/workload_hint_test.c

Source group: `group-004672-b7eb264ed04c`
Grouped report: `Docs/researches/groups/group-004672-b7eb264ed04c_research.md`

## `sources/bpf-next/tools/testing/selftests/thermal/intel/workload_hint/workload_hint_test.c`
Purpose: enables workload hint notifications, optionally configures notification delay, then polls a sysfs workload index attribute and prints decoded workload types. Important symbols are the sysfs attribute constants, `workload_types[]`, optional `slow` mode via `WORKLOAD_SLOW_ENABLE_ATTRIBUTE`, and signal cleanup through `workload_hint_exit()`. Integration role: interactive Intel thermal/workload hint observer rather than strict automated assertion test. Risks/study notes: argument parsing uses `argv[1]` inside a loop over all args, so mixed `slow` and delay arguments are handled loosely; like `power_floor_test`, it depends on hard-coded PCI topology and uses infinite polling.
