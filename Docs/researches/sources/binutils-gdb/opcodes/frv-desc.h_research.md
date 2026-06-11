# Research: sources/binutils-gdb/opcodes/frv-desc.h

Source group: `group-000545-e5c7f4ebb481`
Grouped report: `Docs/researches/groups/group-000545-e5c7f4ebb481_research.md`

## `sources/binutils-gdb/opcodes/frv-desc.h`
- Purpose: machine-generated CGEN descriptor header for the FR-V target. It defines the architectural vocabulary that the rest of `opcodes/` uses: instruction field IDs, operand IDs, hardware/register namespaces, machine/ISA variants, and attribute bit layouts.
- Important symbols/configuration: `CGEN_ARCH frv`, `CGEN_INSN_LSB0_P 1`, fixed 32-bit instruction size via `CGEN_MIN_INSN_SIZE`/`CGEN_MAX_INSN_SIZE`, `CGEN_INT_INSN_P 1`, and operand/ifield/hardware/insn attribute enums plus accessor macros like `CGEN_ATTR_CGEN_INSN_*_VALUE`.
- Register/ABI-relevant content: dense enums for general registers (`GR_NAMES`), floating registers (`FR_NAMES`), coprocessor registers, condition-code registers, accumulators, and a very large `SPR_NAMES` map for special registers. These numeric encodings are the canonical bridge between textual register names and bitfield values.
- Decode/build integration role: `IFIELD_TYPE` and `CGEN_OPERAND_TYPE` define the IDs used by the switch tables in `frv-dis.c` and `frv-ibld.c`; `UNIT_ATTR` and `FR4xx/5xx_MAJOR_ATTR` expose scheduling/classification metadata for opcode tables; `frv_cgen_ifld_table`, attribute tables, keyword tables, and `frv_cgen_hw_table` are declared here for consumers generated elsewhere.
- Dependencies: directly includes `opcode/cgen.h`; everything else in this subset depends on this header plus `frv-opc.h`.
- Risks/study notes: this file is generated and should be traced back to CGEN source, not edited directly. Visible anomalies worth remembering: repeated `extern CGEN_KEYWORD frv_cgen_opval_*` declarations are redundant but usually harmless, and `SPR_NAMES` contains suspicious numbering/duplication around `H_SPR_EDR33`/`H_SPR_EDR36`, which could matter if code assumes unique enum values.
