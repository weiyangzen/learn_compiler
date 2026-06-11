# Research: sources/bpf-next/arch/xtensa/lib/mulsi3.S

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/lib/mulsi3.S`
- Purpose: signed 32-bit multiply helper `__mulsi3`.
- Key symbols/config: selects among `mull`, `mul16u`, `MAC16`, or fully software multiply using add/shift and optional `addx` macros. Handles sign normalization manually in the software path.
- Dependencies/integration: compiler helper exported to modules/toolchain-generated code.
- Risks/study notes: the file is a good survey of Xtensa multiply feature variability. The software path is optimized around four bits per iteration rather than naïve bit-by-bit multiplication.
