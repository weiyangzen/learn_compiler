# Research: sources/binutils-gdb/opcodes/cgen-opc.c

Source group: `group-000539-245140008ba6`
Grouped report: `Docs/researches/groups/group-000539-245140008ba6_research.md`

## `sources/binutils-gdb/opcodes/cgen-opc.c`
Purpose: shared CGEN runtime support for libopcodes. This file provides generic lookup, hashing, instruction extraction, operand decoding, and instruction-value endian/chunk conversion used by generated architecture-specific opcode/assembler/disassembler code.

Important symbols/configuration:
- `cgen_keyword_lookup_name`, `cgen_keyword_lookup_value`, `cgen_keyword_add`, `cgen_keyword_search_*`: maintain `CGEN_KEYWORD` hash tables lazily and support case-insensitive keyword lookup plus iteration.
- `KEYWORD_HASH_SIZE(n)`: tiny fixed sizing heuristic (`17` or `31` buckets), implying expected small keyword sets.
- `cgen_hw_lookup_by_*`, `cgen_operand_lookup_by_*`: linear lookups over CPU descriptor tables.
- `cgen_insn_count`, `cgen_macro_insn_count`: count compiled-in plus runtime-added instruction list nodes.
- `cgen_get_insn_value`, `cgen_put_insn_value`: wrapper around `bfd_get_bits`/`bfd_put_bits`; special-case `cd->insn_chunk_bitsize` to pack/unpack segmented instruction encodings.
- `cgen_lookup_insn`: central decode path. Converts between byte/int instruction forms, consults `cgen_dis_lookup_insn`, checks base mask/value, then invokes target-specific `CGEN_EXTRACT_FN`.
- `cgen_get_insn_operands`, `cgen_lookup_get_insn_operands`: derive operand instance indices from decoded fields.
- Signed overflow policy toggles: `cgen_set_signed_overflow_ok`, `cgen_clear_signed_overflow_ok`, `cgen_signed_overflow_ok_p`.

Dependencies:
- Core CGEN types/macros from `opcode/cgen.h`.
- Memory helpers from `libiberty` (`xmalloc`), bit accessors from `bfd.h`, character classification from `safe-ctype.h`.
- Relies on target-provided callbacks/data in `CGEN_CPU_DESC`: extraction function, operand getter, tables, endianness, instruction chunk size.

Integration role:
- Sits below generated `*-opc.c`, `*-asm.c`, `*-dis.c`, `*-ibld.c` code and above BFD/libopcodes primitives.
- Implements generic behavior so architecture generators only need to emit tables, masks, extractors, and operand semantics.

Risks:
- Multiple `abort()` paths enforce internal invariants rather than recoverable errors: unsupported search specs, chunk-size divisibility issues, alias/length mismatches, missing operand metadata, oversized `nonalpha_chars`.
- `cgen_operand_lookup_by_num` does direct indexing with no bounds check.
- Lookup tables for hardware/operands are linear scans; acceptable for small tables but not optimized.
- `cgen_lookup_insn` allocates a temporary byte buffer whenever `cd->int_insn_p`; repeated decode on hot paths depends on caller usage patterns.

Study notes:
- The keyword table preserves earlier generated keywords by reverse-building the initial table and prepending on collision chains.
- Name hashing can be case-sensitive, but current public lookup intentionally compares case-insensitively.
- Chunked instruction encoding logic is subtle: read path advances forward through chunks, write path stores from the high-bit chunk downward.
