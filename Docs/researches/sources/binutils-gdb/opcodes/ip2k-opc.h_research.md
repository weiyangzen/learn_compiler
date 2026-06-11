# Research: sources/binutils-gdb/opcodes/ip2k-opc.h

Source group: `group-000553-f41ecdda9615`
Grouped report: `Docs/researches/groups/group-000553-f41ecdda9615_research.md`

## `sources/binutils-gdb/opcodes/ip2k-opc.h`
- Generated opcode header for IP2K. It exposes assembler/disassembler configuration knobs, instruction numbering, and the `cgen_fields` layout used by parser/extractor code.
- Important symbols: `CGEN_VALIDATE_INSN_SUPPORTED`, `CGEN_VERBOSE_ASSEMBLER_ERRORS`, custom `CGEN_DIS_HASH_SIZE`/`CGEN_DIS_HASH`, `CGEN_ASM_HASH`, `CGEN_INSN_TYPE`, `MAX_INSNS`, and `struct cgen_fields`.
- Configuration: instruction decode is support-checked against selected machs; disassembly hashing is overridden to use the high three bits of the first byte; all per-instruction fields live in `struct cgen_fields`, including raw opcode subfields and semantic operands like `f_page3` and `f_reti3`.
- Dependencies: it relies on declarations from `ip2k-desc.h` and on CGEN machinery that consumes `CGEN_INIT_PARSE/INSERT/EXTRACT/PRINT` hooks.
- Risks/study notes: `MAX_INSNS` is derived from the last enum entry, so adding instructions in generator input changes ABI-like table sizes; the field struct is intentionally generic and includes entries never used together, so it should be read as a scratch record rather than a semantic AST.
