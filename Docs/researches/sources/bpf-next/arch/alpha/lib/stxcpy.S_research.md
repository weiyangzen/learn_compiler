# Research: sources/bpf-next/arch/alpha/lib/stxcpy.S

Source group: `group-000680-1f2c354ef0ae`
Grouped report: `Docs/researches/groups/group-000680-1f2c354ef0ae_research.md`

## `sources/bpf-next/arch/alpha/lib/stxcpy.S`
- Purpose: generic internal NUL-terminated string-copy core shared by several public string routines.
- Important symbols/config: same internal ABI pattern as the EV6 version: `a0/a1` input, `t9` return, `t12` final-byte bitmask, `a0` final word address; separate aligned and unaligned implementations avoid unsafe overreads and preserve enough state for callers.
- Dependencies/integration/risk: central integration point for `strcpy`, `strcat`, and related helpers; partial-word masking and “don’t read too far on unaligned source” logic are the main things to study.
