# Research: sources/bpf-next/arch/xtensa/lib/lshrdi3.S

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/lib/lshrdi3.S`
- Purpose: 64-bit logical right-shift helper `__lshrdi3`.
- Key symbols/config: shifts below 32 combine halves with `src` and logical-shift the high half; shifts >=32 move high into low and zero high.
- Dependencies/integration: compiler runtime helper.
- Risks/study notes: compare with `ashrdi3.S` to separate logical vs arithmetic behavior.
