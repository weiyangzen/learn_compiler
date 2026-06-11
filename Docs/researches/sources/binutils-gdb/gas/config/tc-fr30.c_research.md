# Research: sources/binutils-gdb/gas/config/tc-fr30.c

Source group: `group-000180-4fc1be20d1b3`
Grouped report: `Docs/researches/groups/group-000180-4fc1be20d1b3_research.md`

## `sources/binutils-gdb/gas/config/tc-fr30.c`
- Purpose: CGEN-based assembler backend for Fujitsu FR30 with delay-slot warnings, branch relaxation metadata, and special parsing for colon-suffixed instruction spellings.
- Important symbols/config: `last_insn_had_delay_slot`, `md_relax_table`, `fr30_insn`, pseudo-op override for `.word`, and `fr30_is_colon_insn`.
- Dependencies/integration: uses FR30 CGEN descriptors/opcodes, GAS relax and relocation hooks, and `gas_cgen_finish_insn`.
- Core behavior: `md_assemble` assembles through CGEN and warns when a `CGEN_INSN_NOT_IN_DELAY_SLOT` instruction follows a delay-slot producer. `md_cgen_lookup_reloc` maps FR30 operand kinds to BFD relocations. `fr30_is_colon_insn` keeps `ldi:8/20/32` and branch `:d` spellings from being misparsed as labels by temporarily restoring the colon and extending the token.
- Risks/study notes: the colon-instruction logic is a front-end string hack, not parser-driven; `md_convert_frag` is empty in this view, so relax conversion details are elsewhere in GAS/CGEN flow; delay-slot checking is warning-only.
