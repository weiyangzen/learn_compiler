## `sources/binutils-gdb/opcodes/m32c-opc.c`

- Purpose: this chunk is a large declarative slice of the M32C opcode table. Each row maps a tokenized assembly spelling to an `ifmt_*` instruction-layout descriptor and a base opcode literal.

- Important symbols/configuration: entries follow a stable schema:
  - token stream: `MNEM`, `OP(...)`, literal punctuation/brackets, and optional variant suffix tokens like `OP(X)`, `OP(S)`, `OP(G)`, `OP(Q)`.
  - operand classes: symbols such as `SRC32ANUNPREFIXED`, `DST32RNPREFIXEDQI`, `DSP_16_U8`, `DSP_24_S16`, `IMM_40_QI` encode register class, prefix state, width, and addressing mode.
  - layout descriptors: long `ifmt_*` names encode operand layout and encoding shape, often including width, displacement size, direct/indirect mode, and prefix state.
  - opcode seeds: trailing hex constants like `0x1c80a`, `0xa9060000`, `0xd10f0000` appear to be the fixed opcode bits for that variant.

- Visible instruction families: this chunk covers many variants of `dsbb`, `divx`, `divu`, `div`, `dec`, `cmpx`, and `cmp`, with exhaustive byte/word/long forms and many addressing modes:
  - direct register (`Rn`, `An`)
  - indirect (`[An]`)
  - displacement-relative (`Dsp-* [An]`)
  - `sb` / `fb` relative forms
  - absolute displacement/immediate forms
  - prefixed and unprefixed operand families

- Dependencies: this table depends on operand macros/classes (`OP(...)` arguments), mnemonic-variant markers (`X/S/G/Q`), and many `ifmt_*` descriptor objects defined elsewhere. The chunk itself is data-heavy and relies on those external definitions for actual encoding/decoding behavior.

- Integration role: within `m32c-opc.c`, this chunk supplies the variant matrix for instruction matching. It is likely used by instruction parsing/printing/encoding logic to select the correct binary form from operand shape plus mnemonic suffix.

- Risks:
  - Extremely high duplication makes single-entry mistakes easy: one wrong `ifmt_*`, signedness tag, displacement width, or opcode literal will silently misencode one addressing form.
  - Semantic name reuse is non-obvious: `div*` rows reuse `ifmt_mulu_*` / `ifmt_shl32_*` / `ifmt_rorc16_*`; `cmp*` rows reuse `ifmt_mov*`, `ifmt_xor*`, `ifmt_tst*`, `ifmt_stz*`. That suggests layout descriptors are structural, not mnemonic-specific.
  - Prefix state and signed/unsigned displacement differences are carried mostly in long symbol names, which is brittle under manual editing.
  - This is a partial view: the chunk starts mid-`dsbb.b` variants and ends mid-`cmp.b${Q}` variants.

- Study notes:
  - Read each row as: `assembly spelling -> operand/addressing classes -> encoding layout -> fixed opcode bits`.
  - The `ifmt_*` naming scheme is the fastest way to understand operand placement; the mnemonic alone is less informative than the layout suffixes.
  - Repeated families are grouped systematically by width and addressing mode, so neighboring rows are useful for spotting intended patterns and anomalies.
