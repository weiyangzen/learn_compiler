# Research: sources/bpf-next/drivers/thermal/intel/intel_hfi.c

Source group: `group-003364-264d8a86024b`
Grouped report: `Docs/researches/groups/group-003364-264d8a86024b_research.md`

## `sources/bpf-next/drivers/thermal/intel/intel_hfi.c`
Implements Intel HFI table management: parse CPUID capabilities, allocate per-package HFI instances, copy hardware tables on package thermal interrupts, and publish CPU capability updates through thermal netlink. Important symbols are `struct hfi_instance`, `struct hfi_features`, `intel_hfi_online()/offline()`, `intel_hfi_process_event()`, and the thermal notifier/syscore hooks; dependencies span CPUID/MSRs, topology, workqueues, and `thermal_genl_*`, and the main study points are package-scoped locking/lifecycle plus the allocation/free calls that pass `nr_table_pages` instead of an obvious byte count.
