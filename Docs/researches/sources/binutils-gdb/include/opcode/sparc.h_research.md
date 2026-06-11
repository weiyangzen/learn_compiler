# Research: sources/binutils-gdb/include/opcode/sparc.h

Source group: `group-000489-8fac3c289394`
Grouped report: `Docs/researches/groups/group-000489-8fac3c289394_research.md`

## `sources/binutils-gdb/include/opcode/sparc.h`
- Purpose: primary SPARC opcode-table contract for GAS/GDB/binutils. It defines architecture taxonomy, opcode table layout, ASI support, capability flags, and encoding helper macros.
- Important symbols: `sparc_opcode_arch_val`, `sparc_opcode_arch`, `sparc_opcode`, `sparc_asi`; architecture helpers like `SPARC_OPCODE_ARCH_MASK` and `SPARC_OPCODE_CONFLICT_P`; instruction flags (`F_DELAYED`, `F_ALIAS`, `F_JSR`, etc.); HWCAP/HWCAP2 feature bits; field-pack macros like `OP2`, `OP3`, `RD`, `RS1`, `SIMM13`.
- Dependencies/integration/risks: depends on `ansidecl.h` and on synchronized definitions in `sparc-opc.c` and ELF hwcap headers, which the comments call out explicitly. This header is central to assembly/disassembly correctness, and the biggest risk is drift between the large operand-grammar comment, the flag bit meanings, and the actual opcode tables.
