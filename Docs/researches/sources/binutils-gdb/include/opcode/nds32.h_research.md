# Research: sources/binutils-gdb/include/opcode/nds32.h

Source group: `group-000487-0d5d8cacbf8d`
Grouped report: `Docs/researches/groups/group-000487-0d5d8cacbf8d_research.md`

## `sources/binutils-gdb/include/opcode/nds32.h`
- Dense bitfield and opcode construction header for Andes NDS32, covering both 32-bit and 16-bit encodings.
- Important symbols: register aliases (`REG_TA`, `REG_FP`, `REG_SP`), bitfield helpers (`__MF`, `__GF`, `__SEXT`), instruction constructors (`N32_TYPE*`, `N16_TYPE*`, `N32_ALU1`, `N32_BR*`, etc.), extractors (`N32_OP6`, `N32_IMM*`, `N16_RT*`), large opcode enums `n32_opcodes` and `n16_opcodes`, plus many legacy `INSN_*` constants.
- Dependencies: uses `ATTRIBUTE_UNUSED`, presumably from toolchain headers; no includes here, so consumers rely on surrounding environment.
- Integration role: this is both a public encoding DSL and a decode helper layer; external assembler/disassembler/simulator code can synthesize, classify, and inspect instructions without hardcoding bit positions.
- Risks: the header is large and duplicative by design; deprecated `INSN_*` macros remain for compatibility and can diverge from preferred `N32_`/`N16_` constructors; register remap tables (`nds32_r45map`, `nds32_r54map`) make compressed-encoding handling easy to misuse if not checked with `N32_IS_*` guards.
- Study notes: separate the file into three parts mentally: generic bitfield helpers, 32-bit encoding families, 16-bit encoding families. Ignore deprecated constants on first pass.
