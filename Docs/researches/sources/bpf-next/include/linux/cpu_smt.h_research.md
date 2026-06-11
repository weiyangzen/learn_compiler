# Research: sources/bpf-next/include/linux/cpu_smt.h

Source group: `group-003751-f1979879b43a`
Grouped report: `Docs/researches/groups/group-003751-f1979879b43a_research.md`

## `sources/bpf-next/include/linux/cpu_smt.h`
Small control surface for SMT state: exported control enum, thread count, enable/disable helpers, and hotplug-SMT entry points. It is consumed by hotplug/mitigation code and collapses to constants/stubs when SMP or HOTPLUG_SMT is absent; callers should not assume runtime support just because the API exists.
