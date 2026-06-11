# Research: sources/binutils-gdb/opcodes/iq2000-desc.h

Source group: `group-000553-f41ecdda9615`
Grouped report: `Docs/researches/groups/group-000553-f41ecdda9615_research.md`

## `sources/binutils-gdb/opcodes/iq2000-desc.h`
- Generated public descriptor header for IQ2000/IQ10. It defines the architectural universe: register names, opcode/function enums, machine/ISA enums, field layouts, operand types, instruction attributes, and hardware classes.
- Important symbols: `GR_NAMES`, primary opcode enums (`OPCODES`, `Q10_OPCODES`), sub-opcode enums (`REGIMM_FUNCTIONS`, `FUNCTIONS`, `COP_*` families), `CGEN_MIN_INSN_SIZE`/`MAX_INSN_SIZE` = 4, and the operand/ifield/hardware/instruction enum spaces.
- Configuration encoded here: 32-bit fixed-width instructions, LSB0 bit numbering, mnemonic operands enabled, and attribute flags rich enough to represent IQ10-specific execution semantics such as `YIELD_INSN`, `LOAD_DELAY`, and `EVEN_REG_NUM`.
- Dependencies: it defines target-specific macro space before including `opcode/cgen.h`, then exports the generated tables and register-keyword object for the rest of libopcodes.
- Risks/study notes: this header is the best map for understanding how IQ2000 and IQ10 diverge at the encoding level; large enum families collapse architectural documentation into code, but some names intentionally alias the same numeric values, especially register synonyms (`rN` and `%N`).
