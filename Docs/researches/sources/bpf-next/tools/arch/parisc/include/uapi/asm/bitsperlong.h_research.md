# Research: sources/bpf-next/tools/arch/parisc/include/uapi/asm/bitsperlong.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/parisc/include/uapi/asm/bitsperlong.h`
- Purpose: parisc word-size selection header for 32-bit vs 64-bit userspace.
- Important symbols and deps: `__BITS_PER_LONG` and `SHIFT_PER_LONG` keyed on `__LP64__`, then generic bitsperlong include.
- Integration/risk/study notes: `SHIFT_PER_LONG` is additional arch metadata some generic bit operations may rely on.
