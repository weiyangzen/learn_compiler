# Research: sources/bpf-next/arch/riscv/include/asm/smp.h

Source group: `group-000857-0bc2a9e097b5`
Grouped report: `Docs/researches/groups/group-000857-0bc2a9e097b5_research.md`

## `sources/bpf-next/arch/riscv/include/asm/smp.h`
RISC-V SMP interface and hartid mapping API. It declares logical-CPU↔hartid maps, IPI send/setup hooks, secondary entry, hotplug helpers, and `raw_smp_processor_id()`; UP builds reduce to trivial stubs tied to `boot_cpu_hartid`. Integration role is scheduler/irq/cpu-hotplug plumbing. Risk/study point: hartid mapping is explicit, not identity-based.
