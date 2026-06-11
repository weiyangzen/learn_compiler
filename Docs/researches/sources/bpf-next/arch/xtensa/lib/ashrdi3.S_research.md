# Research: sources/bpf-next/arch/xtensa/lib/ashrdi3.S

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/lib/ashrdi3.S`
- Purpose: 64-bit arithmetic right-shift helper `__ashrdi3`.
- Key symbols/config: uses `ssr`, `src`, `sra`, and sign-extension for >=32-bit shifts via `srai`.
- Dependencies/integration: libgcc-style helper used when compiler cannot inline 64-bit arithmetic shifts.
- Risks/study notes: unlike logical shift, this preserves sign in the upper half; endian register mapping again matters.
