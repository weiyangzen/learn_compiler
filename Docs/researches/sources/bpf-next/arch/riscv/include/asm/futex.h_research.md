# Research: sources/bpf-next/arch/riscv/include/asm/futex.h

Source group: `group-000856-6476007dc9a6`
Grouped report: `Docs/researches/groups/group-000856-6476007dc9a6_research.md`

## `sources/bpf-next/arch/riscv/include/asm/futex.h`
Implements futex atomic ops and cmpxchg on user addresses using AMOs/LRSC wrapped with exception-table based fault recovery. Dependencies are `uaccess.h`, `asm-extable.h`, and optional user access enable/disable hooks; the main risk is user-fault handling correctness around inline asm labels and extable fixups.
