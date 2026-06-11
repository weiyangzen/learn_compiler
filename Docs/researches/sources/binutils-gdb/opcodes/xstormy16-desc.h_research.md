# Research: sources/binutils-gdb/opcodes/xstormy16-desc.h

Source group: `group-000582-e3963a016aba`
Grouped report: `Docs/researches/groups/group-000582-e3963a016aba_research.md`

## `sources/binutils-gdb/opcodes/xstormy16-desc.h`
- Purpose: generated public header describing xstormy16 CGEN architecture constants, enums, attribute indices, operand/ifield/hardware IDs, and exported tables.
- Important symbols: architecture sizing (`CGEN_MIN_INSN_SIZE`, `CGEN_MAX_INSN_SIZE`, `CGEN_INT_INSN_P`), machine/ISA enums, register/condition keyword enums, operand/ifield/hardware enums, and declarations for keyword/tables like `xstormy16_cgen_opval_gr_names`.
- Dependencies/config: includes `opcode/cgen.h` and establishes the compile-time contract shared by generated assembler/disassembler code and any target-specific CGEN helpers.
- Integration role, risks, study notes: this header effectively defines the ABI between generated files; duplicated declaration of `xstormy16_cgen_opval_gr_Rb_names` is visible but harmless in C; because IDs are used as array indexes throughout generated code, enum stability matters.
