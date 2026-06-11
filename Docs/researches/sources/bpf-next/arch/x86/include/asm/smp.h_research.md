# Research: sources/bpf-next/arch/x86/include/asm/smp.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/smp.h`
- Core SMP interface for x86. Declares per-CPU topology masks and CPU numbers, `smp_ops`, numerous bring-up/teardown/IPI functions, shared-cache mask helpers, and boot control constants.
- Integration spans scheduler IPIs, CPU hotplug, AP boot, NMI selftest, cache writeback broadcast, and paravirt. Risks: many operations are indirect through `smp_ops`, and behavior splits sharply between SMP and UP builds.
