# Research: sources/bpf-next/arch/arc/kernel/unaligned.h

Source group: `group-000682-89e8886bfc52`
Grouped report: `Docs/researches/groups/group-000682-89e8886bfc52_research.md`

## `sources/bpf-next/arch/arc/kernel/unaligned.h`
This header just declares `misaligned_fixup()` or supplies a stub that always returns failure when emulation is disabled. It is the compile-time abstraction used by trap handlers. Integration role is simple feature gating. Study note: behavior differences are entirely config-driven here.
