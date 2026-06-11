# Research: sources/bpf-next/arch/x86/include/asm/spinlock.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/spinlock.h`
- Top-level x86 spinlock include. Sets `SPIN_THRESHOLD`, then selects qspinlock and qrwlock implementations.
- Integration role is arch lock policy, not implementation detail. Study note: old ticket-lock comment remains as context, but actual code now routes through queued lock headers.
