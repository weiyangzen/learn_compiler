# Research: sources/bpf-next/arch/x86/events/probe.c

Source group: `group-000912-1dca7037444f`
Grouped report: `Docs/researches/groups/group-000912-1dca7037444f_research.md`

## `sources/bpf-next/arch/x86/events/probe.c`
- Purpose: helper to probe MSR-backed PMU capabilities and toggle sysfs event-group visibility based on what the CPU/hypervisor actually exposes.
- Important symbols/config: `perf_msr_probe()` walks a `struct perf_msr[]`, optionally skips checks with `no_check`, applies per-entry `test()` and `mask`, reads MSRs with `rdmsrq_safe()`, and returns a bitmask of available entries. `not_visible()` forces hidden sysfs groups during probing.
- Dependencies/integration: used by RAPL and likely other PMU drivers that build event groups from MSR availability; depends on `probe.h` layout and sysfs `attribute_group.is_visible`.
- Risks/study notes: probing R/O MSRs is unreliable under virtualization, which the comment calls out. The function mutates `grp->is_visible`, so callers must use stable static attribute groups and understand the visibility side effect.
