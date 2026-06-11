## `sources/binutils-gdb/opcodes/m32c-opc.c` (chunk)

**Purpose**  
This chunk is a large declarative slice of the M32C opcode table. Each record maps one assembly spelling plus operand/addressing-mode pattern to an instruction-format descriptor (`ifmt_*`) and a base opcode word/longword. The visible region covers many variants of `neg`, `mulu`, `mul`, `mulex`, and some `mulu.l`/`mul.l`.

**Important symbols / structure**  
Each table entry has the same shape:
- A leading metadata/flags block, here always `{ 0, 0, 0, 0 }` in the visible slice.
- A syntax template built from `MNEM`, literal punctuation, and `OP(...)` operand tokens.
- A pointer to an encoding descriptor such as `ifmt_xor32_w_basic_Unprefixed_16_Unprefixed_src32_Rn_direct_Unprefixed_HI_dst32_Rn_direct_Unprefixed_HI`.
- A literal opcode seed like `{ 0xc90c }` or `{ 0xa50c0000 }`.

Notable operand/config tokens visible here:
- Width/type markers: `HI`, `QI`, `SI`.
- Register/address families: `SRC16*`, `DST16*`, `SRC32*`, `DST32*`, `Rn`, `An`, `R3`, `r2r0`.
- Addressing forms: direct, indirect, absolute, `sb` relative, `fb` relative, `An` relative.
- Displacement/immediate sizes: `DSP_16_U8/U16/U24`, `DSP_24_*`, `DSP_32_*`, `DSP_40_*`, `IMM_16/24/32/40_*`.
- Prefix state is explicit in names: `Unprefixed` vs `Prefixed`.

**Dependencies**  
This table depends on definitions not shown in the chunk:
- `OP(...)` and `MNEM` macros/token encoders.
- The many `ifmt_*` format descriptors, which appear to encode operand layout and bitfield packing.
- The surrounding opcode-table type/array and whatever matcher/assembler/disassembler consumes it.

**Integration role**  
This is core binary-tooling data: it enumerates legal M32C instruction encodings across operand widths and addressing modes. The assembler can use the syntax template plus `ifmt_*` descriptor to encode bytes; a disassembler/decoder can use the same metadata in reverse. The chunk is especially important for multiplication-family coverage because it expands one mnemonic into hundreds of concrete encodings.

**Patterns visible in this chunk**
- `neg.b`/`neg.w` are expanded over register, indirect, `sb`, `fb`, and absolute addressing.
- `mulu` and `mul` are listed separately, but often reuse the same `ifmt_*` family with only the opcode constant changed.
- `mulu.l`/`mul.l` use `Prefixed` 32-bit destination operands and the fixed accumulator target `r2r0`.
- `mulex` is encoded with the same style of format reuse seen elsewhere.
- The naming of `ifmt_*` descriptors reflects bit layout, not mnemonic semantics; e.g. `neg` and `mulex` entries point at format names that mention unrelated operations like `shl`, `exts`, or `xor`.

**Risks / maintenance concerns**
- This is highly repetitive and likely generated; manual edits are error-prone.
- Semantic intent lives mostly in comments and opcode constants, while `ifmt_*` names describe structural layout. That makes hand-auditing easy to misread.
- Small opcode deltas distinguish `mul` from `mulu`; a single hex typo could silently swap signed/unsigned behavior or addressing-mode selection.
- Because prefix state and operand width are encoded in long identifier names, accidental cross-linking to the wrong `ifmt_*` symbol is a realistic regression risk.

**Study notes**
- Read entries as: “mnemonic spelling” -> “operand token pattern” -> “format descriptor” -> “opcode seed”.
- The comment above each entry is the quickest way to understand intent; the `ifmt_*` symbol is better treated as a packing schema key.
- Compare adjacent `mulu` vs `mul` rows to learn which opcode bits toggle signedness/variant selection.
- Compare 16-bit (`SRC16*`/`DST16*`) and 32-bit (`SRC32*`/`DST32*`) families to see how the table scales the same instruction across architectural register banks and displacement widths.
