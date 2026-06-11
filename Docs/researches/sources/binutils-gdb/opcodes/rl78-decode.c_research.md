# Research: sources/binutils-gdb/opcodes/rl78-decode.c

Source group: `group-000575-9d07f30c0198`
Grouped report: `Docs/researches/groups/group-000575-9d07f30c0198_research.md`

## `sources/binutils-gdb/opcodes/rl78-decode.c`
- Purpose: generated RL78 instruction decoder for GNU opcodes; it consumes instruction bytes through a callback and fills `RL78_Opcode_Decoded` with mnemonic ID, syntax template, operand metadata, flags, size, and byte count.
- Important symbols: `rl78_decode_opcode()` is the entry point; `LocalData` carries decode state and byte source; `immediate()` reads 1/2/3-byte immediates with optional sign extension; `set_bit()` upgrades register/indirect operands into bit-addressed forms; `saddr()` and `sfr()` map 8-bit short-address and SFR encodings into RL78 absolute addresses.
- Decode DSL/macros: `ID`, `SYNTAX`, `OP`/`OPX`, `DR`/`SR`/`DM`/`SM`, `DB`/`SB`, `COND`, `W`, and flag macros (`Fz`, `Fzac`, etc.) compress per-opcode table actions into a large switch. `GETBYTE` both fetches bytes and stores them in `rl78->op` buffer accounting via `n_bytes`.
- Dependencies: relies heavily on `opcode/rl78.h` for enums/struct layout (`RL78_Opcode_Decoded`, operand kinds, register IDs, conditions, ISA IDs, PSW flags), plus `bfd.h`/`opintl.h` for diagnostics and GNU infrastructure.
- Integration role: this is the semantic core used by the RL78 disassembler/printer; `syntax` strings emitted here are later interpreted by `rl78-dis.c`. ISA-specific behavior is already encoded here, notably the G14-only reinterpretation of `mov %s0, #imm` to `mulhu`/`divwu`/`mach*` based on special SFR writes.
- Notable behavior: opcode `0x11` is an `es:` prefix handled by setting `use_es` on operands and restarting decode; branch targets are materialized as immediates relative to `pc`; special aliases like `ei`/`di` are formed by recognizing `set1/clr1` on PSW bit 7.
- Risks: the file is generated and huge, so manual edits are fragile and will be lost; unsupported patterns usually just set `syntax = "*unknown*"` rather than surfacing a structured error; `GETBYTE` silently returns `0` once `OP_BUF_LEN` is exceeded, so overlong encodings would degrade into wrong decodes rather than a hard failure; correctness depends on many hardcoded address constants and line-order comments like the “branch before shift-count zero” cases.
- Study notes: read this as a table generator output, not hand-authored logic. The key to understanding it is operand slot discipline (`op[0]` destination-ish, `op[1]` source/condition/target), the syntax mini-language strings, and the handful of helper functions/macros rather than the individual case bodies.
