# Research: sources/bpf-next/arch/x86/include/asm/softirq_stack.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/softirq_stack.h`
- Chooses x86-64-specific IRQ stack support or generic softirq stack support depending on config.
- Integration is stack management abstraction only. Study note: the interesting behavior is delegated entirely to included headers.
