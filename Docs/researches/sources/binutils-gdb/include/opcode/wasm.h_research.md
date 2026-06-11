# Research: sources/binutils-gdb/include/opcode/wasm.h

Source group: `group-000491-9471633db522`
Grouped report: `Docs/researches/groups/group-000491-9471633db522_research.md`

## `sources/binutils-gdb/include/opcode/wasm.h`
- Purpose: X-macro opcode list for WebAssembly assembler/disassembler support.
- Important symbols: repeated `WASM_OPCODE(code, mnemonic, input_type, output_type, opcode_class, signedness)` invocations encode the full table.
- Dependencies: this header is not standalone; includers must define `WASM_OPCODE` plus the identifiers used as type/class/signedness tokens (`i32`, `void`, `binary`, `signed`, etc.).
- Integration role: single source of truth for generating enums, tables, validators, or decoder logic via multiple inclusion with different macro definitions.
- Risks/study notes: `get_global`/`set_global` reuse `get_local`/`set_local` opcode classes, so consumers must know whether class names are semantic or merely parser categories; `signature` reuses byte `0x60`, explicitly as an assembler-only pseudo-op, so consumers must not treat the list as a pure one-to-one bytecode map.
