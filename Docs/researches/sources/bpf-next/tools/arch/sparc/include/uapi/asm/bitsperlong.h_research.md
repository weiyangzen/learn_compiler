# Research: sources/bpf-next/tools/arch/sparc/include/uapi/asm/bitsperlong.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/sparc/include/uapi/asm/bitsperlong.h`
- Purpose: sparc word-size selection header.
- Important symbols and deps: `__BITS_PER_LONG` chosen by `__sparc__ && __arch64__`, then generic include.
- Integration/risk/study notes: include guard name mentions alpha, which looks copied, but visible behavior is still straightforward.
