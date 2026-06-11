## `sources/binutils-gdb/opcodes/m32c-opc.c` (chunk)

This chunk is generated opcode-description data for the M32C backend. It defines many `static const CGEN_IFMT` records, then begins the main `m32c_cgen_insn_opcode_table[MAX_INSNS]` that maps human-readable instruction syntax to an instruction format object plus a packed opcode key. In this slice, the dominant families are `mov*`, `ste*`, `stc*`, `jsri*`, `cmp*`, `clip*`, bit operations, `adjnz*`, `add*`, and then large `extz`/`exts`/`xor` tables.

Important symbols and configuration visible here:
- `CGEN_IFMT`: per-encoding format descriptor. Initializers consistently look like `{ base_bits, total_bits, opcode_mask_or_base, { field list... } }`.
- `F(...)` / `F_*`: field selectors for operands and fixed bit positions, e.g. `F_DSP_16_U8`, `F_SRC32_AN_UNPREFIXED`, `F_DST32_RN_PREFIXED_HI`, `F_IMM_12_S4`, `F_LAB_24_8`.
- `ATTRIBUTE_UNUSED`: many format objects are emitted whether or not every variant is referenced.
- Macro reset before the opcode table:
  - `#undef F`
  - `#define A(a) (1 << CGEN_INSN_##a)`
  - `#define OPERAND(op) M32C_OPERAND_##op`
  - `#define MNEM CGEN_SYNTAX_MNEMONIC`
  - `#define OP(field) CGEN_SYNTAX_MAKE_FIELD (OPERAND (field))`
- `m32c_cgen_insn_opcode_table`: each entry contains syntax tokens, a pointer to one `ifmt_*` object, and a numeric opcode signature.

Dependencies visible from the chunk:
- CGEN infrastructure types/macros: `CGEN_IFMT`, `CGEN_OPCODE`, `CGEN_SYNTAX_*`, `CGEN_INSN_*`.
- Target-specific operand enums/macros: `M32C_OPERAND_*`.
- A large shared vocabulary of field descriptors for register classes, prefixes, displacements, immediates, labels, and bit bases.
- The table clearly expects other code to consume these descriptors for encoding/decoding; that logic is not in this chunk.

Integration role:
- The `ifmt_*` objects describe exact bit layouts for assembler/disassembler use.
- The opcode table provides the bridge from parsed syntax like `extz ${Dsp-24-u8}[sb],$Dst32RnPrefixedHI` to the correct binary layout.
- Naming is systematic and encodes semantics: mnemonic, data width, prefix state, displacement width, addressing mode, source/destination class. That naming scheme is effectively part of the maintenance interface.

Risks and maintenance concerns:
- This is highly duplication-heavy generated data; manual edits are error-prone.
- Some direct/indirect variants share identical masks and field lists, so meaning depends on higher-level operand classification rather than this blob alone.
- Small mismatches between syntax strings, `ifmt_*` names, and packed opcode constants would be hard to spot in review.
- The chunk ends mid-table, so variant completeness cannot be verified from this excerpt alone.
- Alias behavior is visible: `exts.b` entries often reuse `ifmt_extz*` format objects and differ only in opcode key, so semantic distinction lives outside the format struct.

Study notes:
- Read the `ifmt_*` names as compressed metadata; they are the fastest way to understand each encoding.
- The opcode table comments are useful canonical assembly examples and show how CGEN tokenizes syntax.
- Prefix state matters a lot here: `Prefixed`, `Unprefixed`, `ExtPrefixed`, `ExtUnprefixed` appear as separate encoding families.
- Addressing-mode explosion is a core theme: register direct, `An` direct/indirect, `sb` relative, `fb` relative, absolute, and multiple displacement widths (`u8/u16/u24`, `s8/s16`).
- For deeper study, follow one family end-to-end, e.g. `extz` or `xor`, and compare how syntax entries select among the related `ifmt_*` variants.
