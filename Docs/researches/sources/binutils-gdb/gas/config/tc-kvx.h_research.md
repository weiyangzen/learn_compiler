# Research: sources/binutils-gdb/gas/config/tc-kvx.h

Source group: `group-000185-b03b2e8a6237`
Grouped report: `Docs/researches/groups/group-000185-b03b2e8a6237_research.md`

## `sources/binutils-gdb/gas/config/tc-kvx.h`
- Purpose: KVX target header defining assembler environment structures, token model, and GAS hook macros.
- Important symbols/types:
  - Token structures: `token_s`, `token_list`, `token_class`, `token_classes`.
  - Assembler state: `kvx_as_options`, `kvx_as_params`, `kvx_as_env`.
  - `O_pseudo_fixup` aliases `O_md1` for custom relocation pseudo-functions.
- Important configuration: dynamic target format via `kvx_target_format()`, little-endian output, `WORKING_DOT_WORD`, `REPEAT_CONS_EXPRESSIONS`, custom fix/symbol extra fields, listing configuration, `DIFF_EXPR_OK`, CFI support, no subsection post-alignment.
- Important hooks: label hooks (`tc_frob_label`, `tc_check_label`), line hook, emitted noop hook, relocation forcing policies, subtraction-validation hooks, custom `TC_CONS_FIX_NEW`, alignment handler, DWARF/CFI callbacks.
- Dependencies: includes `opcode/kvx.h`, ELF KVX definitions, hash table support, and assumes external parser/setup functions such as `parse`, `setup`, `cleanup`.
- Integration role: formalizes the large amount of KVX-specific state and redirects GAS core behavior into KVX-owned implementations.
- Risks: several macros aggressively override default GAS behavior (`tc_fix_adjustable`-style logic via relocation hooks, always custom align handling, local subtraction validation); correctness depends on consistent use of custom pseudo-fixup and parser APIs.
- Study notes: this header is essential for understanding what parts of KVX are conventional GAS and what parts are effectively a target-specific assembler framework embedded in GAS.
