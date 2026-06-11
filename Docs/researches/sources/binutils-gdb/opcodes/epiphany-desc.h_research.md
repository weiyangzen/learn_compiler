# Research: sources/binutils-gdb/opcodes/epiphany-desc.h

Source group: `group-000542-072a6d41a106`
Grouped report: `Docs/researches/groups/group-000542-072a6d41a106_research.md`

## `sources/binutils-gdb/opcodes/epiphany-desc.h`
- Purpose: Generated public CPU-description header for Epiphany CGEN users.
- Important symbols: Architecture constants (`CGEN_ARCH`, min/max insn sizes, `CGEN_INT_INSN_P`, `CGEN_MNEMONIC_OPERANDS`), large enum sets for opcodes/conditions/register names/mach/isa/ifields/hardware/operands/insn attributes, attribute accessor macros, max counts (`MAX_ISAS`, `MAX_MACHS`, `MAX_IFLD`, `MAX_HW`, `MAX_OPERANDS`), and external declarations for keyword/hardware tables.
- Dependencies: Includes `opcode/cgen.h` after defining Epiphany-specific enum/macros that CGEN core code uses.
- Integration role: Shared ABI contract tying generated assembler/disassembler code to CGEN runtime and table layouts.
- Risks: This header is highly coupled to generated `.c` files; any manual edits would be unsafe. Duplicate extern declaration for `epiphany_cgen_opval_gr_names` is visible and likely harmless but notable.
- Study notes: Many operand kinds are virtual or semantic-only, reflecting CGEN’s separation between syntax-visible operands and actual encoded fields.
