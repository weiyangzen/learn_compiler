## `sources/binutils-gdb/opcodes/kvx-opc.c`

This chunk is table-driven ISA metadata, not executable logic. It finishes a large `kv3_v2` opcode descriptor array and then starts `kv4_v1` register-file/register-name tables used by the KVX opcode backend. The visible code is clearly intended for assembler/disassembler-style encode/decode, where instruction selection, formatting, and register naming are controlled by static data.

**Purpose**
- The opcode entries describe many `kv3_v2` instructions, especially:
  - LSU/store forms such as `so`, `sq`, `sw`, `xso`, `xlo`
  - ALU/shift/bitwise forms such as `srabos`, `srad`, `sraw`, `srl*`, `srs*`, `ord`, `orw`, `xorw`, `nord`, `nxord`
  - vector/TCA/BCU-style ops such as `xcopy*`, `xmma*`, `xmove*`, `xsplat*`, `xsendrecvo`
  - system/control ops such as `stop`, `syncgroup`, `waitit`, `tlbread`, `tlbwrite`, `wfxl`, `wfxm`
- The `kvx_kv4_v1_regfiles[]`, `kvx_kv4_v1_registers[]`, and `kvx_kv4_v1_dec_registers[]` arrays define register-space layout and name aliases for a newer architecture/version (`kv4_v1`).

**Important symbols and configuration**
- Opcode records use fields like:
  - `.as_op`: mnemonic
  - `.codewords`: opcode/mask/flag tuples for 32/64/96-bit encodings
  - `.wordcount`, `.coding_size`: instruction width
  - `.bundling`: execution-slot / reservation metadata
  - `.format`: ordered operand-descriptor pointers such as `&kv3_v2_registerw_opnd`, `&kv3_v2_signed10_opnd`, `&kv3_v2_extend27_offset27_opnd`
  - `.fmtstring`: assembly pretty-printer template
- Encoding variants are systematic:
  - `simple` = 1 word / 32-bit
  - `double` = 2 words / 64-bit
  - `triple` = 3 words / 96-bit
  - extended immediates are carried by extra codewords flagged with `kvxOPCODE_FLAG_IMMX0` / `IMMX1`
- Mode gating is present almost everywhere with `kvxOPCODE_FLAG_MODE64|kvxOPCODE_FLAG_MODE32`.
- Functional-unit routing is explicit through bundling/reservation enums like `Bundling_kv3_v2_LSU`, `..._TINY`, `..._TCA`, `..._BCU`, `..._MAU`.
- `kvx_kv4_v1_regfiles[]` partitions the logical register namespace into ranges such as GPR, PGR, QGR, SFR, X16R, X2R, X32R, X4R, X64R, XBR, XCR, XMR, XTR, XVR.
- `kvx_kv4_v1_registers[]` stores `{ decoded_value, "name" }` pairs and includes many aliases:
  - scalar GPRs: `$r0`…`$r63`
  - paired/quad aliases: `$r0r1`, `$r0r1r2r3`, `.lo/.hi/.x/.y/.z/.t`
  - special registers: `$pc`, `$ps`, `$sp`, `$tp`, `$fp`, `$rp`, many `$sN`, `$vsfrN`
  - vector/aggregate `a*` register families and packed aliases
- `kvx_kv4_v1_dec_registers[]` is a reverse lookup from decode ordinal to an index into `kvx_kv4_v1_registers[]`.

**Dependencies**
- Visible dependencies are all symbolic/table-based:
  - operand descriptors like `kv3_v2_*_opnd`
  - flag constants like `kvxOPCODE_FLAG_MODE64`, `..._ALU`, `..._LSU`
  - bundling/reservation enums
  - `struct kvx_Register`
- Those definitions are not shown here, so this chunk depends on surrounding file/header declarations to interpret operands, hazard classes, and architectural register classes.

**Integration role**
- This is core backend metadata for GNU `opcodes` support of KVX.
- The opcode table likely feeds instruction matching, encoding, and disassembly formatting.
- The register tables likely feed register parsing, alias resolution, and printed register names across assembler/disassembler paths.
- The version split is visible in the chunk itself: `kv3_v2` opcode data is adjacent to `kv4_v1` register metadata, so one source file appears to centralize multi-version architectural description.

**Risks**
- The file is highly repetitive and likely generated; manual edits would be error-prone.
- Many mnemonics have multiple width/operand variants sharing the same `.as_op`; correctness depends on exact mask specificity and table ordering.
- Aliased registers are extremely dense. A single off-by-one in `kvx_kv4_v1_registers[]` or `kvx_kv4_v1_dec_registers[]` would silently misname registers during decode.
- Some opcode comments start with `~_Opcode-...`; the meaning of that marker is not visible here, so changing or filtering entries without broader context would be risky.
- The chunk ends mid-array, so any reasoning about full `kv4_v1` decode coverage must remain provisional.

**Study notes**
- Read this as declarative ISA data, not handwritten logic.
- For opcodes, the useful pattern is: mnemonic -> operand descriptor list -> codeword width -> bundling class.
- For registers, track three layers separately:
  - register-file range metadata
  - printable register aliases
  - decode-index indirection
- The chunk suggests a backend that models both encoding length and pipeline/resource constraints directly in opcode metadata, which is important if later code performs bundle legality or hazard-aware assembly/disassembly.
