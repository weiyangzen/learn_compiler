# Research: sources/bpf-next/arch/xtensa/lib/modsi3.S

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/lib/modsi3.S`
- Purpose: signed 32-bit remainder helper `__modsi3`.
- Key symbols/config: hardware `rems` fast path or software division-like remainder loop. Divide-by-zero again uses `ill` + `"DIV0"`.
- Dependencies/integration: same trap coupling as `divsi3.S`; includes `__nsau_data` table fallback when `XCHAL_HAVE_NSA` is absent.
- Risks/study notes: the optional lookup table is part of the no-NSA software implementation surface and should be considered ABI-relevant data.
