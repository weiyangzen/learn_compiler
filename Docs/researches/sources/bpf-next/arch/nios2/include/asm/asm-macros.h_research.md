# Research: sources/bpf-next/arch/nios2/include/asm/asm-macros.h

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/nios2/include/asm/asm-macros.h`
- Purpose/integration: reusable Nios II assembler macros for bit tests/manipulation, 32-bit immediates, and stack push/pop.
- Key symbols/deps: macros `ANDI32`, `ORI32`, `XORI32`, `BT*`, `TST*`, `PUSH`, and `POP`.
- Risks/study notes: several combined-immediate macros are worth reading carefully. `ORI32` appears to use `reg2` again in the low-half `ori`, which would discard the earlier `orhi` result; `ANDI32` similarly uses `movhi` followed by `movui`, which looks suspicious for full-width mask construction. The BTRBZ/BTRBNZ comment-to-branch behavior also deserves verification.
