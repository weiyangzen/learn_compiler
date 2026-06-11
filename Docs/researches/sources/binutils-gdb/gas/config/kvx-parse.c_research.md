# Research: sources/binutils-gdb/gas/config/kvx-parse.c

Source group: `group-000172-95d15f8bb667`
Grouped report: `Docs/researches/groups/group-000172-95d15f8bb667_research.md`

## `sources/binutils-gdb/gas/config/kvx-parse.c`
Purpose: KVX assembler parser driver implementing tokenization, instruction-prefix trie lookup, token-class assignment/promotion, recursive-descent parsing over precomputed grammar rules, and diagnostic reporting.

Important symbols/configuration:
- Relocation/pseudo-function helpers:
  - `has_relocation_of_size` filters immediate classes based on relocation semantics and `env.params.arch_size`.
  - `kvx_get_pseudo_func2` matches symbol pseudo-functions against allowed reloc variants and available modes.
- Trie implementation for instruction names:
  - `node_s`/`node_list_s`, `insert`, `longest_match`, `free_node`.
- Tokenization/classification:
  - `read_token`, `get_token_class`, `is_insn`, `promote_token`.
  - Immediate parsing uses GAS `expression()` and distinguishes concrete constants, `O_symbol`, and `O_pseudo_fixup`.
- Parser:
  - `parse_with_restarts` walks `env.rules` using `steering_rule` entries, supports epsilon rules, limited backtracking, and token “promotion”.
  - `assign_final_values` postprocesses modifier values.
  - `parse` drives the full parse and emits `as_bad` diagnostics, optionally richer when `env.opts.diagnostics` is enabled.
- Lifecycle:
  - `setup` selects ISA tables by ELF core id (`ELF_KVX_CORE_KV3_1`, `KV3_2`, `KV4_1`) and builds the instruction trie.
  - `cleanup` frees trie storage.

Dependencies:
- GAS core: `as.h`, `expression`, `input_line_pointer`, `as_bad`, `str_hash_find`.
- KVX-specific environment from `kvx-parse.h`, including global `env`, token classes, rules, reloc hash, pseudo-function tables, modifier tables, and setup routines.
- ELF architecture ids from `<elf/kvx_elfids.h>`.

Integration role:
- This is the front-end parser core for KVX GAS. It sits between raw source text and later operand insertion/encoding, using grammar tables and token metadata prepared elsewhere.

Risks:
- Many parser decisions depend on global mutable `env`, so behavior is configuration-sensitive and not reentrant.
- The recursive parser/backtracking flow is subtle; failure recovery uses farthest-error heuristics rather than a formal parse forest.
- Token promotion logic for immediates/register classes is dense and entwined with relocation legality, making regressions likely when adding new operand classes.
- The file itself flags part of the trie representation as “This is bad!”, suggesting known technical debt.

Study notes:
- Instruction tokenization is optimized by trie longest-prefix matching, avoiding naive scan of all mnemonics.
- `promote_token` and `get_token_class` are central to understanding how one lexical token can satisfy broader/narrower grammar classes.
- `assign_final_values` shows parsing uses pseudo-classes first, then normalizes values for actual encoding later in `tc-kvx.c`.
