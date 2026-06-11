## `sources/binutils-gdb/opcodes/m32c-opc.c`

This chunk is a table-driven slice of the M32C opcode description database. It encodes many instruction variants as data records: each entry pairs a comment showing canonical assembly syntax, a tokenized syntax template (`MNEM`, `OP(...)`, punctuation), an instruction-format descriptor pointer (`ifmt_*`), and one or more base opcode words. The visible region covers large parts of `sbb`, `rot`, `rorc`, `rolc`, `pusha`/`push`/`pop`, `or`, and `not`, across byte/word/long widths and 16-bit vs 32-bit address spaces.

Important visible symbols and conventions:
- `MNEM` marks the mnemonic slot; suffix macros like `OP(X)`, `OP(G)`, `OP(S)`, `OP(Q)` appear to inject opcode-family modifiers.
- `OP(...)` names operand classes and addressing forms, e.g. `SRC16AN`, `DST16RNQI`, `DSP_16_U8`, `IMM_24_HI`, `DST32ANUNPREFIXED`, `DST32ANPREFIXED`.
- Width/type suffixes are encoded in operand names: `QI`/`HI`/`SI` and displacement/immediate sizes like `U8`, `U16`, `U24`, `S8`, `S16`.
- Addressing modes are explicit in token streams: register direct (`Rn`, `An`), indirect (`[...]`), stack-base relative (`[sb]`), frame-base relative (`[fb]`), and absolute.
- Format descriptors are heavily reused across mnemonics. Many `sbb` and `or` entries still reference `ifmt_xor*` descriptors, implying the format object describes bit layout/addressing rather than mnemonic semantics.
- Opcode constants are stored as literal initializers like `{ 0xb9ca0000 }`, `{ 0xa93f }`, `{ 0x77300000 }`; operand width changes usually expand encoded word size.

Dependencies and integration role:
- This chunk depends on macro and type definitions not shown here: operand-token macros, the `ifmt_*` descriptor objects, and the instruction-record struct layout.
- It likely feeds both assembler parsing and disassembler/decoder selection, since each record contains both assembly syntax and machine encoding metadata.
- The distinction between `Prefixed` and `Unprefixed` 32-bit operand classes suggests the table participates in ISA-extension/prefix decoding, not just mnemonic printing.

Risks visible in this chunk:
- High copy/paste density makes silent encoding bugs plausible; hundreds of rows differ by only one operand class or opcode nibble.
- Table order likely matters for parser/disassembler precedence. Duplicated-looking syntaxes can therefore be intentional but fragile.
- One concrete ambiguity is visible: `or.b${S} #${Imm-8-QI},r0l` appears twice with different format/opcode pairs (`ifmt_tst32...` at `0x4400` and `ifmt_stz16...` at `0x9c00`). Without surrounding selection rules, this is a correctness hotspot.
- Reuse of `ifmt_xor*` for `or`/`sbb` is probably deliberate, but it raises maintenance risk because semantic intent is not obvious from the descriptor name.
- Comments are the only human-friendly normalization layer here; if comments, token streams, and opcodes diverge, review is difficult.

Study notes:
- Read this file as generated declarative data, not handwritten control flow.
- The fastest way to understand a family is to track one mnemonic across dimensions: operand width, displacement size, addressing base (`An`/`sb`/`fb`/absolute), and 16-bit vs 32-bit destination class.
- The naming scheme itself is a map of the ISA: `ifmt_<family>_<width>_<shape>_src..._dst...` captures operand topology compactly.
- For auditing, compare neighboring rows in small blocks; each block usually changes exactly one addressing-mode or immediate/displacement width parameter.
