## `sources/binutils-gdb/opcodes/rx-decode.c`

Partial-view notes for the tail of the RX decoder function.

- Purpose: this chunk finishes a large generated opcode dispatch tree. It decodes late-stage prefixed RX instructions, emits trace text, applies operand/flag metadata through macros, and returns `rx->n_bytes`.

- Source-of-truth signal: repeated `#line ... "rx-decode.opc"` directives show this `.c` file is generated from [`rx-decode.opc`]. Direct edits here are high-risk because regeneration would overwrite them.

- Dispatch structure:
  - The chunk opens with repeated `GETBYTE (); switch (op[2] & 0xf0)` ranges that route many encodings to shared labels `op_semantics_139` and `op_semantics_140`, which are defined earlier in the file.
  - Top-level `case 0xfe` and `case 0xff` then decode concrete 3-byte instruction families.
  - `default: UNSUPPORTED();` is the fallback at each level, so unsupported encodings fail explicitly.

- Important visible instruction families under `0xfe`:
  - `op_semantics_141`: `mov%s %0, [%1, %2]`
    - Extracts `sz = (op[1] >> 4) & 0x03`, `isrc = op[1] & 0x0f`, `bsrc = (op[2] >> 4) & 0x0f`, `rdst = op[2] & 0x0f`.
    - Emits `ID(movbir); sBWL(sz); DR(rdst); SRR(isrc); S2R(bsrc); F_____`.
  - `op_semantics_142`: `mov%s [%1, %2], %0`
    - Same operand extraction pattern.
    - Emits `ID(movbi); sBWL(sz); DR(rdst); SRR(isrc); S2R(bsrc); F_____`.
  - `op_semantics_143`: `movu%s [%1, %2], %0`
    - Same register fields, but unsigned size handling via `uBW(sz)`.
    - Emits `ID(movbi); uBW(sz); ...`.

- Important visible instruction families under `0xff`:
  - 3-register integer ALU ops:
    - `op_semantics_144`: `sub %2, %1, %0` with `F_OSZC`
    - `op_semantics_145`: `add %2, %1, %0` with `F_OSZC`
    - `op_semantics_146`: `mul %2, %1, %0` with `F_____`
    - `op_semantics_147`: `and %2, %1, %0` with `F__SZ_`
    - `op_semantics_148`: `or %2, %1, %0` with `F__SZ_`
    - `op_semantics_149`: `xor %2, %1, %0` with `F__SZ_`
  - 3-register floating-point ops:
    - `op_semantics_150`: `fsub %2, %1, %0`
    - `op_semantics_151`: `fadd %2, %1, %0`
    - `op_semantics_152`: `fmul %2, %1, %0`
  - Common operand layout:
    - `rdst = op[1] & 0x0f`
    - `srca = (op[2] >> 4) & 0x0f`
    - `srcb = op[2] & 0x0f`

- Dependencies and integration role:
  - Heavy macro dependency: `GETBYTE`, `SYNTAX`, `ID`, `DR`, `SR`, `SRR`, `S2R`, `sBWL`, `uBW`, `F_*`, `UNSUPPORTED`.
  - Runtime state comes from `op[]`, `trace`, and `rx->n_bytes`.
  - `printf`-based trace output includes ANSI color codes and raw instruction bytes, so this decoder doubles as a debugging/introspection surface.

- Risks:
  - The generated switch forest is intentionally repetitive; manual maintenance is error-prone.
  - `switch (op[2] & 0x00)` always collapses to `0x00`; that is a generator artifact, not meaningful logic, but it makes review harder.
  - Opcode class selection is encoded partly in `op[1]` high bits and partly in `op[2]` nibbles; off-by-nibble mistakes would silently misdecode instructions.
  - Flag metadata is embedded per instruction (`F_OSZC`, `F__SZ_`, `F_____`); incorrect flag masks would affect downstream semantic consumers even if mnemonic text looks correct.

- Study notes:
  - Read this as generated pattern-matching code, not handwritten control flow.
  - The `goto op_semantics_*` labels are deduplication points for opcode ranges where only operand bits vary.
  - The inline comments after some blocks (`SBB`, `CMP`, `EMUL`, `OR`, `XOR`) hint that adjacent semantic families exist nearby or earlier, useful for tracing opcode table organization.
