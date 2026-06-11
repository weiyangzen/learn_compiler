# `sources/binutils-gdb/opcodes/m32c-opc.c` (chunk `chunk-fe78d8028cf4-00001-of-00016`)

This is a machine-generated CGEN opcode-description source for the M32C target in GNU binutils/GDB. In this chunk, the file is dominated by `static const CGEN_IFMT` definitions: declarative instruction-format records that describe encoded bit layouts, operand field placements, opcode masks, and total instruction sizes for many M32C instruction/addressing-mode variants. This is not handwritten algorithmic logic; it is target metadata compiled into the assembler/disassembler layer.

Important visible symbols:
- `m32c_asm_hash(const char *mnem)`: assembler mnemonic hash helper. It special-cases `j*` conditionals, `sc*`, and `bm*` so related mnemonics hash together instead of by full name. That is a target-specific lookup optimization for parsing mnemonics.
- `asm_hash_insn_p`, `asm_hash_insn`, `dis_hash_insn_p`, `dis_hash_insn`: forward declarations separating assembler-side and disassembler-side hashing/filtering responsibilities.
- `#define F(f) &m32c_cgen_ifld_table[M32C_##f]`: convenience macro mapping symbolic field IDs to entries in the generated instruction-field table.
- `CGEN_IFMT` objects such as `ifmt_extz32_*`, `ifmt_exts32_*`, `ifmt_xor32_*`, `ifmt_xor16_*`, `ifmt_xchg*`, `ifmt_tst32_*`: format descriptors. The names encode operation, operand width, immediate/displacement size, prefixing mode, and addressing mode.
- `ifmt_empty`: zeroed fallback/placeholder format.

Dependencies and configuration visible here:
- Local/target headers: `m32c-desc.h`, `m32c-opc.h`.
- Binutils/common headers: `sysdep.h`, `ansidecl.h`, `bfd.h`, `symcat.h`, `libiberty.h`.
- CGEN infrastructure assumptions: `CGEN_ASM_HASH_SIZE`, `CGEN_INSN`, `CGEN_INSN_INT`, `CGEN_IFMT`, `m32c_cgen_ifld_table`, and `M32C_*` field enums/macros must be defined elsewhere.

Integration role:
- These `CGEN_IFMT` tables are the structural backbone used by M32C opcode matching, operand extraction, encoding, and disassembly formatting.
- The visible naming pattern shows the generator emitting separate formats for prefixed vs unprefixed encodings, direct/indirect/register/relative/absolute operands, and signed vs unsigned displacements (`DSP_*_S*` vs `DSP_*_U*`).
- The chunk covers many instruction families and addressing combinations, suggesting later parts of the file likely bind these formats to concrete instruction definitions.

Risks and caveats:
- The file header explicitly says `DO NOT EDIT`; direct edits are brittle and should be made in the CGEN source descriptions instead.
- Many formats differ only by one field or signedness flag, so subtle generator/spec mistakes can produce large systematic encoding/decoding bugs.
- Because this chunk is only a partial view, the actual instruction table entries, format consumers, and any validation logic are not visible; conclusions here are limited to format metadata and hashing helpers.
- Some masks repeat across variants while operand field descriptors differ; correctness depends entirely on surrounding decode-selection logic not shown here.

Study notes:
- Read the format names left-to-right: operation (`xor`, `tst`, `xchg`, `extz32`, `exts32`), operand width (`16`, `32`, `b`, `w`), immediate/displacement width, then addressing/prefix mode.
- Each `CGEN_IFMT` initializer appears to follow the pattern `{ base_bits, total_bits, opcode_mask, { field refs..., { 0 } } }`.
- To understand a specific instruction family, track the referenced field symbols like `F_DSP_24_U8`, `F_SRC32_AN_PREFIXED`, `F_DST32_RN_UNPREFIXED_HI`; they are the true ABI-relevant operand layout vocabulary for this target.
