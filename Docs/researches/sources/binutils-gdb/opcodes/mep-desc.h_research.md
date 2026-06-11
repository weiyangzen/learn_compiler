# Research: sources/binutils-gdb/opcodes/mep-desc.h

Source group: `group-000563-afe0706a0886`
Grouped report: `Docs/researches/groups/group-000563-afe0706a0886_research.md`

## `sources/binutils-gdb/opcodes/mep-desc.h`

- Purpose: machine-generated CGEN descriptor header for the MeP target. It defines the architecture-wide enums, limits, attribute layouts, and extern declarations that the assembler/disassembler/build-extract code uses as its shared ABI.
- Important symbols/configuration:
  - `CGEN_ARCH mep`, `CGEN_SYM(s)`, `HAVE_CPU_MEPF`.
  - Instruction geometry: `CGEN_MIN_INSN_SIZE 2`, `CGEN_MAX_INSN_SIZE 4`, `CGEN_INT_INSN_P 1`, `CGEN_INSN_LSB0_P 0`.
  - ISA/machine enums: `MACH_ATTR`, `ISA_ATTR`; these bound `MAX_MACHS`/`MAX_ISAS`.
  - Large generated enum sets for `IFIELD_TYPE`, `CGEN_HW_TYPE`, and `CGEN_OPERAND_TYPE`; these are the numeric contract used by decode/print/build switch statements.
  - Attribute enums/macros for ifields, hardware, operands, and instructions, e.g. `CGEN_ATTR_CGEN_OPERAND_*_VALUE` and `CGEN_ATTR_CGEN_INSN_*_VALUE`.
  - MeP-specific instruction attributes include optional feature bits (`OPTIONAL_*`), control-transfer markers, `MAY_TRAP`, VLIW restrictions, `LATENCY`, `CONFIG`, and `SLOTS`.
- Dependencies: includes `opcode/cgen.h`; declares extern keyword tables (`mep_cgen_opval_h_*`), hardware table, ifield table, and attribute tables consumed by the rest of libopcodes.
- Integration role: this header is the typed schema for the generated MeP backend. `mep-dis.c` and `mep-ibld.c` depend on these enum ordinals and attribute accessors matching the generated opcode tables.
- Risks:
  - It is generated and clearly marked read-only, so any manual edits would be overwritten.
  - Many downstream switches rely on exact enum numbering; regeneration mismatches across generated files would break decode/print/build logic.
  - The huge operand/ifield space includes IVC2/VLIW-specialized entries, so partial support elsewhere can easily leave “known enum, no useful behavior” gaps.
- Study notes:
  - Start here to map operand ids like `MEP_OPERAND_PCREL24A2` or slot ids like `SLOTS_P0S` to later switch cases.
  - `CGEN_INT_INSN_P 1` matters: the builder/extractor paths optimize around integral instruction values rather than bytewise assembly.
