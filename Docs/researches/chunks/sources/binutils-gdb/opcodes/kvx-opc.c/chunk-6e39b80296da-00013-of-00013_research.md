## `sources/binutils-gdb/opcodes/kvx-opc.c`

This chunk is the tail of a generated/data-driven opcode description table for KVX, dominated by `kv4_v1` instruction forms plus the file’s final cross-version lookup tables. Each entry describes one assembler-visible variant: mnemonic (`.as_op`), binary encoding (`.codewords[].opcode/.mask/.flags`), instruction length (`.wordcount`, `.coding_size`), execution-slot metadata (`.bundling`, reservation), operand schema (`.format`), and assembly pretty-print template (`.fmtstring`). The visible range covers many `s*`, `x*`, load/store, shuffle, system, TLB, and vector/TCA forms, then terminates the opcode array with a sentinel and a comment noting `1230` instructions.

Important symbols/configuration visible here:
- Per-variant operand descriptors such as `kv4_v1_registerw_opnd`, `kv4_v1_signed10_opnd`, `kv4_v1_upper27_lower5_opnd`, `kv4_v1_extend27_offset27_opnd`, `kv4_v1_splat32_opnd`, `kv4_v1_qindex_opnd`.
- Encoding flags like `kvxOPCODE_FLAG_MODE64`, `kvxOPCODE_FLAG_MODE32`, `kvxOPCODE_FLAG_IMMX0`, `kvxOPCODE_FLAG_IMMX1`, `kvxOPCODE_FLAG_ALU`, `kvxOPCODE_FLAG_LSU`; these distinguish ISA mode support and multiword immediate extension behavior.
- Bundling/resource classes such as `Bundling_kv4_v1_TINY`, `_LITE`, `_LSU`, `_TCA`, `_MAU`, with matching `Reservation_*` values. These look essential for packetization/scheduler legality, not just syntax.
- Final exported dispatch tables:
  - `kvx_core_info_table[] = { &kvx_kv3_v1_core_info, &kvx_kv3_v2_core_info, &kvx_kv4_v1_core_info }`
  - `kvx_registers_table[]`
  - `kvx_modifiers_table[]`
  - `kvx_regfiles_table[]`
  These unify per-core metadata behind indexed arrays, implying upstream code selects a core/version and then dereferences the matching tables.

Dependencies and integration role:
- This file depends on many externally defined operand descriptors, register arrays, modifier arrays, regfile arrays, and core-info structs for KV3/KV4 variants.
- The opcode records are likely consumed by binutils opcode/assembler/disassembler code to parse operands, match mnemonics, encode immediates, decode machine words, and enforce bundle/resource constraints.
- Multiword variants (`double`, `triple`) show the integration between primary opcode words and immediate-extension words via `IMMX0/IMMX1`, with format descriptors like `upper27_lower10` or `extend27_upper27_lower10` stitching the value back together.
- Repeated mnemonics with distinct operand forms (`sb`, `sd`, `sh`, `sw`, `xlo`, `scall`, `set`, `wfxl`, `wfxm`) indicate overload resolution is table-driven by masks and operand descriptors rather than handwritten logic.

Risks:
- The table is extremely repetitive; correctness depends on every opcode/mask/format/bundling tuple being perfectly aligned. Small generator or edit mistakes would silently misencode or misdecode instructions.
- Many mnemonics have overlapping families of 32/64/96-bit encodings and register/immediate forms; ambiguity resolution depends on masks and operand schemas being non-conflicting.
- LSU forms (`sb/sd/sh/sw/so/sq/xso/xlo`) mix condition/mask bits, scaled addressing, and multiple immediate widths; extension-word flag mistakes would likely break relocation/encoding paths.
- Some late entries are marked with `~_Opcode...` comments, which suggests aliases, compatibility forms, or generated metadata variants; if toolchain consumers assume uniqueness by mnemonic, these may be subtle edge cases.

Study notes:
- Read this as declarative ISA metadata, not executable logic. The key pattern is: mnemonic + encoding words + operand schema + scheduling class.
- The `xlo` family is a good representative of complexity: scalar/vector destinations, masking, qindex/pack variants, and 1/2/3-word offset encodings all share one mnemonic family.
- The final four global tables are the main non-`kv4_v1` content in this chunk and are important because they expose how the rest of binutils selects architecture-specific opcode/register metadata across `kv3_v1`, `kv3_v2`, and `kv4_v1`.
