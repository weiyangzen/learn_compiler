# Research: sources/bpf-next/arch/mips/include/uapi/asm/break.h

Source group: `group-000785-4bbae454bc98`
Grouped report: `Docs/researches/groups/group-000785-4bbae454bc98_research.md`

## `sources/bpf-next/arch/mips/include/uapi/asm/break.h`
- UAPI enumeration of MIPS `break` codes used by debuggers, probes, BUG traps, and emulators.
- Important symbols: `BRK_USERBP`, `BRK_BUG`, `BRK_UPROBE`, `BRK_KPROBE_*`, `BRK_MEMU`, `BRK_MULOVF`.
- Study note: these values are instruction-encoding ABI; probe/trap machinery elsewhere keys off them.
