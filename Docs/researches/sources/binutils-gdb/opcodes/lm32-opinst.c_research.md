# Research: sources/binutils-gdb/opcodes/lm32-opinst.c

Source group: `group-000555-aaee97358d8e`
Grouped report: `Docs/researches/groups/group-000555-aaee97358d8e_research.md`

## `sources/binutils-gdb/opcodes/lm32-opinst.c`
- Purpose: generated semantic operand-instance table for LM32. It annotates each instruction with input/output operand roles, hardware kinds, modes, and special flags such as conditional references.
- Important symbols/config: `sfmt_*_ops` arrays describe operand usage per semantic format; `lm32_cgen_opinst_table` maps every `CGEN_INSN_TYPE` to one of those arrays; `lm32_cgen_init_opinst_table` attaches the opinst pointer to each instruction descriptor.
- Dependencies: uses hardware enums from `lm32-desc.h`, modes from CGEN, and instruction numbering from `lm32-opc.h`. It does not perform encoding/decoding itself; it is metadata for higher-level semantic consumers.
- Integration role: useful for simulators, analyzers, or other CGEN clients that need operand read/write sets independent of syntax. Examples include branches marking `pc` as output and loads/stores expressing memory operands explicitly.
- Risks/study notes: some semantic names are verbose synthesized expressions like `h_memory_SI_add__SI_r0_ext__SI_trunc__HI_imm`; those are generated artifacts, not hand-maintained APIs. Aliases usually reuse the semantic format of their underlying base instruction, which is helpful when comparing canonical vs alias behavior.
