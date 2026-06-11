## `sources/binutils-gdb/opcodes/m32c-opc.c`

This chunk is a dense slice of the M32C opcode-definition table. Each entry pairs an assembly spelling from the comment and tokenized operand syntax (`MNEM`, `OP(...)`, literal punctuation/chars) with a format descriptor pointer (`ifmt_*`) and a base opcode word/words. The visible region is dominated by `adc` and `add` variants across operand widths (`.b`, `.w`, `.l`), addressing modes, immediates, and prefixed vs unprefixed register banks.

Important visible symbols and structure:
- Token-building macros/constants: `MNEM`, `OP(X)`, `OP(S)`, `OP(G)`, plus many operand classes such as `DSP_24_U16`, `SRC32ANPREFIXED`, `DST32RNPREFIXEDHI`, `IMM_40_QI`, `SRC16AN`, `DST16RNHI`.
- Format descriptors encode operand shape and machine encoding layout, e.g. `ifmt_tst32_w_24_16_Prefixed_40_Prefixed_*`, `ifmt_xor16_w_basic_16_*`, `ifmt_mov32_l_16_16_Unprefixed_32_Unprefixed_*`, `ifmt_sbb32_b_imm_G_*`.
- Opcode payloads are literal numeric templates such as `{ 0x1a30400 }`, `{ 0xb1ff0000 }`, `{ 0xc902 }`; these are the ABI-relevant part of the table.
- Comments are effectively the human-readable source of truth for each addressing-mode variant.

Dependencies and integration role:
- This code depends on a large predeclared vocabulary of operand tokens and `ifmt_*` descriptors defined elsewhere in the M32C opcode machinery.
- The naming suggests table-driven integration with assembler/disassembler logic: syntax matcher/parser uses the token stream, while encoder/decoder logic uses the referenced `ifmt_*` layout plus opcode constants.
- Prefixed/unprefixed and `HI`/`QI` suffixes show that the table carries CPU-width/register-bank distinctions directly in metadata rather than open-coded logic.

Notable patterns in this chunk:
- `adc` is exhaustively expanded for prefixed 32-bit forms, then 16-bit forms, then immediate forms.
- `add` follows the same exhaustive expansion, including short `S` forms and wider `G` forms.
- Addressing-mode coverage is systematic: direct register, direct address register, indirect `[An]`, displacement off address register, `sb` relative, `fb` relative, and absolute displacements/immediates.

Risks and review notes:
- The table is highly repetitive and likely generated; manual edits are risky because one missing or mistyped variant would silently drop or misencode an instruction form.
- Descriptor names often do not match the mnemonic text literally, e.g. `adc` entries referencing `ifmt_tst32_*`, `ifmt_xor16_*`, `ifmt_mov32_*`, `ifmt_or16_*`, `ifmt_sbb32_*`. That may be intentional descriptor reuse, but it is a maintainability hazard because semantic intent is obscured.
- Encoding literals differ by small bit changes across neighboring rows; copy/paste errors would be hard to spot in review without generator/spec cross-checks.
- The chunk is partial and ends mid-entry (`& ifmt_xor...`), so any conclusions here apply only to the visible table slice.

Study notes:
- Read these entries as triples: assembly comment -> tokenized syntax -> encoding format/opcode.
- The fastest way to understand a family is to compare one mnemonic across width and addressing-mode axes rather than linearly reading the table.
- Suffix conventions visible here matter: `HI` vs `QI` tracks operand width class, `Prefixed` vs `Unprefixed` tracks register/encoding mode, and `DSP_*` / `IMM_*` encode displacement/immediate width and signedness.
