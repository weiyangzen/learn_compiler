# Research: sources/bpf-next/arch/xtensa/lib/umulsidi3.S

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/lib/umulsidi3.S`
- Purpose: unsigned 32x32->64 multiply helper `__umulsidi3`.
- Key symbols/config: supports `muluh`, mixed `mul16/mull`, `MAC16`, or a custom helper-based software path. The no-multiply-hardware case defines an internal simplified multiply subroutine with different calling details under CALL0 ABI.
- Dependencies/integration: compiler helper for 64-bit arithmetic; extremely dependent on Xtensa ABI and feature macros.
- Risks/study notes: this is one of the more complex libgcc-replacement files because it must synthesize a 64-bit product across many hardware profiles. CALL0 vs windowed ABI differences are explicit and worth tracing carefully.
