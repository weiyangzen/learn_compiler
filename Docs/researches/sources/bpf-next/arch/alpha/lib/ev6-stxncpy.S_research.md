# Research: sources/bpf-next/arch/alpha/lib/ev6-stxncpy.S

Source group: `group-000680-1f2c354ef0ae`
Grouped report: `Docs/researches/groups/group-000680-1f2c354ef0ae_research.md`

## `sources/bpf-next/arch/alpha/lib/ev6-stxncpy.S`
- Purpose: EV6 internal bounded string-copy core for `strncpy`, `stpncpy`, and `strncat`.
- Important symbols/config: extends `stxcpy`’s internal ABI with count in `a2`, end-of-count bitmask in `t10`, and remaining word count in `a2`; merges end-of-string and end-of-count handling.
- Dependencies/integration/risk: tricky because it must stop on either count or NUL without overreading and still report enough state for callers to finish padding/termination.
