# Research: sources/binutils-gdb/opcodes/ip2k-desc.h

Source group: `group-000553-f41ecdda9615`
Grouped report: `Docs/researches/groups/group-000553-f41ecdda9615_research.md`

## `sources/binutils-gdb/opcodes/ip2k-desc.h`
- Generated public descriptor header for the IP2K backend. It defines the architectural constants, enums, attribute accessors, and types that the rest of the generated IP2K files compile against.
- Important symbols: `CGEN_ARCH ip2k`, `CGEN_MIN_INSN_SIZE`/`MAX_INSN_SIZE` = 2, `CGEN_INT_INSN_P = 1`, instruction/operand/ifield/hardware enums, and `REGISTER_NAMES`, which gives symbolic identities for special registers and memory-mapped control registers.
- Configuration encoded here: instructions are LSB0 bit-numbered, mnemonics may contain operand syntax (`CGEN_MNEMONIC_OPERANDS`), and the target exposes one ISA (`ISA_IP2K`) with multiple machines. Attribute enums define what later code can test, including address semantics and control-transfer flags.
- Dependencies: it includes `opcode/cgen.h` after defining target-specific enum space and macros, which lets generic CGEN helpers specialize on these declarations.
- Risks/study notes: this header is the canonical map from symbolic operands to concrete bit positions/types, so it is the best starting point for understanding generated extractor/printer switches; several enum entries intentionally alias the same numeric register value, which can make reverse lookup ambiguous.
