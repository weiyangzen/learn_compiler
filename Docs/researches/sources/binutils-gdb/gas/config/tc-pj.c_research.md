# Research: sources/binutils-gdb/gas/config/tc-pj.c

Source group: `group-000193-564b60ec9b9a`
Grouped report: `Docs/researches/groups/group-000193-564b60ec9b9a_research.md`

## `sources/binutils-gdb/gas/config/tc-pj.c`
Purpose: GAS backend for PicoJava. It hashes opcode metadata, supports endian-selection pseudo-ops/options, parses relocation decorators like `%hi16/%lo16`, emits instructions/fake opcodes, and applies PJ-specific relocations.

Important symbols/configuration:
- `pending_reloc`: global state carrying a `%hi16`/`%lo16` relocation modifier from operand parse into fixup creation.
- `little` / `big` and pseudo-ops `.ml` / `.mb`: switch `target_big_endian`.
- `pj_cons_fix_new_pj`: custom `cons` fixup hook choosing code/data relocation kinds and honoring `pending_reloc`.
- `c_to_r`: maps operand descriptor codes from `opcode/pj.h` to BFD relocations.
- `ipush_code`: fake opcode expansion into two real instructions with `DIR16` and `HI16` relocations.
- `fake_opcode`, `alias`, `md_begin`: opcode-table initialization plus compatibility aliases.
- `md_assemble`: manual instruction parser/emitter using `pj_opc_info` metadata and per-operand fixups.
- `md_apply_fix`: writes final bytes for PJ-specific reloc types and respects code-vs-data endianness.

Dependencies:
- `opcode/pj.h` and external `pj_opc_info[512]` define the real instruction table and operand descriptors.
- GAS fixup/expression APIs and BFD PJ relocation enums such as `BFD_RELOC_PJ_CODE_HI16`, `..._DIR16`, `..._DIR32`.
- `dwarf2_emit_insn` for debug line integration.

Integration role:
- `md_begin` selects target arch/mach and builds the opcode namespace.
- `TC_CONS_FIX_NEW` is redirected in the header so data directives participate in PJ relocation conventions.
- `tc_gen_reloc` serializes fixups with `fx_addnumber` as addend.
- Endianness is target-global for data, but executable sections are always emitted big-endian in `md_number_to_chars`.

Risks:
- `pending_reloc` is implicit cross-function state; missed cleanup can leak relocation mode across operands. The file even checks this with `"Something forgot to clean up"`.
- `md_assemble` emits fixups for every operand based on table-driven sizes but does little operand-count/shape validation beyond expression parsing.
- Fake opcode `ipush` forbids relocation decorators and hardcodes a 6-byte expansion.
- Relaxation is intentionally unsupported; header macros fatal out if generic code tries to use it.

Study notes:
- The core design is “opcode table + reloc-decorator state machine,” much simpler than ns32k or PDP-11.
- Endianness behavior is nonuniform: code is always big-endian, data follows selected target endianness.
