# Research: sources/bpf-next/lib/cmpdi2.c

Source group: `group-003957-323807b0831a`
Grouped report: `Docs/researches/groups/group-003957-323807b0831a_research.md`

## `sources/bpf-next/lib/cmpdi2.c`
- Purpose: libgcc-compatible 64-bit signed compare helper.
- Important symbols: `__cmpdi2(long long a, long long b)` returning `0`, `1`, or `2`.
- Dependencies/config: uses `DWunion` from `linux/libgcc.h`; exported symbol.
- Integration role: compiler runtime support on targets needing out-of-line 64-bit comparison.
- Risks: return-value convention is libgcc-specific, not C comparator style.
- Study notes: compares signed high word first, then unsigned low word.
