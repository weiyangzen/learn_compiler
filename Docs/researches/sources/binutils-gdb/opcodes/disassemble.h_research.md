# Research: sources/binutils-gdb/opcodes/disassemble.h

Source group: `group-000542-072a6d41a106`
Grouped report: `Docs/researches/groups/group-000542-072a6d41a106_research.md`

## `sources/binutils-gdb/opcodes/disassemble.h`
- Purpose: Internal libopcodes header declaring architecture disassembler entrypoints, selected factory/free helpers, and the internal assertion macro.
- Important symbols: `print_insn_*` prototypes for many targets, `csky_get_disassembler`, `rl78_get_disassembler`, `disassemble_free_riscv`, `disassemble_free_powerpc`, `opcodes_assert`, and `OPCODES_ASSERT`.
- Dependencies: Includes public `dis-asm.h`; consumed by `disassemble.c` and target implementations that need cross-file declarations.
- Integration role: Provides the shared internal ABI for dispatch code and target object files.
- Risks: Prototype drift would break build/link compatibility across many conditionally compiled targets.
- Study notes: This header is intentionally internal to the opcodes library, not a public frontend header.
