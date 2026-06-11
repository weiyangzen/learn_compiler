# Research: sources/bpf-next/arch/arc/include/asm/module.h

Source group: `group-000681-c75cdfa34ecb`
Grouped report: `Docs/researches/groups/group-000681-c75cdfa34ecb_research.md`

## `sources/bpf-next/arch/arc/include/asm/module.h`
Adds ARC module-specific metadata storage in `struct mod_arch_specific`, mainly unwind table bookkeeping and `secstr`. Integration role is module loader support. Risk is only present when DWARF unwind is enabled.
