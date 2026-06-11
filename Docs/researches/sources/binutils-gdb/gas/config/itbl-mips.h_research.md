# Research: sources/binutils-gdb/gas/config/itbl-mips.h

Source group: `group-000172-95d15f8bb667`
Grouped report: `Docs/researches/groups/group-000172-95d15f8bb667_research.md`

## `sources/binutils-gdb/gas/config/itbl-mips.h`
Purpose: target-adaptation header connecting generic instruction-table (“itbl”) code to MIPS coprocessor opcode structures.

Important symbols/configuration:
- Processor-space constants: `NUMBER_OF_PROCESSORS 4`, `MAX_BITPOS 31`.
- COP encoding/decoding macros:
  - `MIPS_ENCODE_COP_NUM`
  - `MIPS_IS_COP_INSN`
  - `MIPS_DECODE_COP_NUM`
  - `MIPS_DECODE_COP_COFUN`
- Generic itbl bridge macros:
  - `ITBL_IS_INSN`, `ITBL_DECODE_PNUM`, `ITBL_ENCODE_PNUM`
  - `ITBL_OPCODE_STRUCT`, `ITBL_OPCODES`, `ITBL_NUM_OPCODES`, `ITBL_NUM_MACROS`

Dependencies:
- `opcode/mips.h` for `mips_opcode`, `mips_opcodes`, `NUMOPCODES`, `M_NUM_MACROS`.

Integration role:
- Lets shared coprocessor-table support code operate on MIPS by supplying ISA-specific encoding rules and opcode-table bindings.

Risks:
- Macro arithmetic on raw opcode fields is compact but easy to misuse; bit-position assumptions are fixed to MIPS encoding.
- Header exposes no type safety; all integration is preprocessor-driven.

Study notes:
- `MIPS_OPCODE_COP0` encodes the COPz+CO major opcode pattern, and the generic layer appears to treat coprocessor number as a pluggable “processor number”.
