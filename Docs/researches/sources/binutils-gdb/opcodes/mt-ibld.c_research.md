# Research: sources/binutils-gdb/opcodes/mt-ibld.c

Source group: `group-000569-9c68bb00af3b`
Grouped report: `Docs/researches/groups/group-000569-9c68bb00af3b_research.md`

## `sources/binutils-gdb/opcodes/mt-ibld.c`
- Purpose: generated instruction builder/extractor for MT. It owns bitfield insertion/extraction, operand-level encode/decode routines, and field getter/setter plumbing used by assembler and disassembler paths.
- Core logic: `insert_normal` validates range/sign rules and packs a value into an instruction bitfield; `extract_normal` slices bits back out and sign-extends when `CGEN_IFLD_SIGNED` is set. `insert_insn_normal` and `extract_insn_normal` walk CGEN syntax streams, delegating operand handling through per-operand switch statements.
- Important symbols: `mt_cgen_insert_operand`, `mt_cgen_extract_operand`, `mt_cgen_get_int_operand`, `mt_cgen_get_vma_operand`, `mt_cgen_set_int_operand`, `mt_cgen_set_vma_operand`, and `mt_cgen_init_ibld_table`.
- Target-specific transforms: `LOOPSIZE` encodes as `value >> 2` on insert and decodes as `(value << 2) + 8`, so the stored field represents loop length in word-like units with a bias. `IMM16`/`IMM16O` both use signed 16-bit storage; PC-relative interpretation happens later during printing/relocation, not here.
- Integration role: this file is the glue between symbolic operands and raw instruction bits. `mt-opc.c` supplies syntax/format/masks, while `mt-dis.c` and GAS-style assembly logic consume these insert/extract handlers through the `CGEN_CPU_DESC`.
- Risks/study notes: because `CGEN_INT_INSN_P` is enabled, many paths operate on whole-instruction integers rather than byte arrays; endianness handling is deferred and must stay consistent with `cgen_get_insn_value`/`cgen_put_insn_value`. Range checks are generic and may reject values before relocation-adjustment if callers do not normalize fields correctly.
