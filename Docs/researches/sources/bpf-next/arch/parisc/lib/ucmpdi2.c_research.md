# Research: sources/bpf-next/arch/parisc/lib/ucmpdi2.c

Source group: `group-000806-f1c836cc48e1`
Grouped report: `Docs/researches/groups/group-000806-f1c836cc48e1_research.md`

## `sources/bpf-next/arch/parisc/lib/ucmpdi2.c`
- Purpose: libgcc-style helper for unsigned 64-bit comparison on targets that need an out-of-line routine.
- Important symbols/deps: `__ucmpdi2`, `union ull_union`, and `word_type` from `<linux/libgcc.h>`. Study notes: return convention is GCC helper style (`0` less, `1` equal, `2` greater), so callers depend on this exact encoding.
