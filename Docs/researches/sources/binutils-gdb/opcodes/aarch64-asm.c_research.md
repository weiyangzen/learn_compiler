# Research: sources/binutils-gdb/opcodes/aarch64-asm.c

Source group: `group-000531-1783ae7ceaff`
Grouped report: `Docs/researches/groups/group-000531-1783ae7ceaff_research.md`

## `sources/binutils-gdb/opcodes/aarch64-asm.c`
- Purpose: core handwritten AArch64 encoding engine for `libopcodes`. It turns a validated `aarch64_inst` into a machine instruction word, handling field packing, operand-specific encodings, alias rewrites, special flag-driven encodings, qualifier-variant encodings, and verifier calls.
- Important symbols: utility packers `insert_fields`, `insert_all_fields*`; a large family of `aarch64_ins_*` operand inserters for GPR/FPR/SIMD/SVE/SME/system/address/immediate forms; alias converters like `convert_lsl_to_ubfm`, `convert_mov_to_movewide`, `convert_cset_to_csinc`; encoding passes `do_special_encoding`, `aarch64_encode_variant_using_iclass`, and the top-level `aarch64_opcode_encode`.
- Dependencies/integration: relies on types/tables/helpers from `aarch64-opc.h` and related code: `insert_field`, `extract_field`, `aarch64_fields`, qualifier utilities, operand metadata, verifier callbacks, constraint matchers, and translated diagnostics via `opintl.h`. It works together with generated dispatch in `aarch64-asm-2.c`.
- Risks: correctness is distributed across constraint checking, alias conversion, per-operand inserters, special flag encoders, iclass-specific variant encoding, and verifier passes. Many paths assume prior validation and use `assert`/`abort`, so malformed internal state is fatal. The function also mutates a copy of the instruction during alias lowering, which is safe here but important for debugging.
- Study notes: read `aarch64_opcode_encode` first to understand the pipeline, then `aarch64_find_real_opcode`/alias conversion, then `do_special_encoding`, then individual inserters for the operand family you care about. SVE/SME handling is present directly here, not isolated elsewhere.
