# Research: sources/bpf-next/arch/alpha/lib/ev6-stxcpy.S

Source group: `group-000680-1f2c354ef0ae`
Grouped report: `Docs/researches/groups/group-000680-1f2c354ef0ae_research.md`

## `sources/bpf-next/arch/alpha/lib/ev6-stxcpy.S`
- Purpose: EV6 internal string-copy core used by `strcpy`, `stpcpy`, and `strcat`.
- Important symbols/config: nonstandard internal ABI: input `a0/a1`, return address in `t9`, outputs final-byte bitmask in `t12` and final written-word address in `a0`; separate aligned and unaligned paths avoid overreading source.
- Dependencies/integration/risk: correctness is shared by several public string routines; partial-word termination and unaligned-source safety are the critical study areas.
