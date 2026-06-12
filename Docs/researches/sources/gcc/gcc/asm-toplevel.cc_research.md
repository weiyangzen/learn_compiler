# Research: sources/gcc/gcc/asm-toplevel.cc

## Purpose

`asm-toplevel.cc` analyzes translation-unit-level inline assembly so interprocedural analysis and LTO do not incorrectly rename, partition, or drop symbols referenced from top-level asm blocks. It adds a dedicated IPA pass that marks referenced symbols as fragile and keeps local definitions colocated with their callers/referrers when required.

## Important APIs and data structures

- `mark_fragile_ref_by_asm(symtab_node*, bool maybe_local=false)`: central marker that sets `ref_by_asm` and, for local-or-possibly-local symbols, forces symbol/table-unit retention flags.
- `constraint_data`: small helper struct carrying the current `asm_node` and whether the walked constraint is a definition.
- `walk_through_constraints`: tree walker used on `ASM_INPUTS` and `ASM_OUTPUTS` to discover referenced decls.
- Top-level drivers:
  - `analyze_toplevel_extended_asm()`: handles `ASM_EXPR` nodes with explicit operand constraints.
  - `ipa_asm_heuristics()`: scans raw asm strings for identifier-looking tokens.
- IPA pass wrapper:
  - `pass_ipa_asm`, `make_pass_ipa_asm_lgen`, `make_pass_ipa_asm_wpa`.

## Control flow

- For extended asm:
  - `analyze_toplevel_extended_asm` iterates `symtab->first_asm_symbol()`.
  - For each `ASM_EXPR`, it walks inputs and outputs with `walk_tree`.
  - `walk_through_constraints` resolves each variable/function decl to a `symtab_node`, records it in `asm_node::symbols_referenced`, and marks special cases such as local definitions that must not be implicitly defined or renamed.
- For heuristic scanning:
  - `ipa_asm_heuristics` builds a map from assembler names to `symtab_node`s.
  - In WPA it only indexes public symbols to avoid ambiguity across partitions; outside WPA it indexes all symbols.
  - It tokenizes each top-level raw asm string, treating identifier-like sequences as potential symbol references and labels when followed by `:`.
  - Matches are sent to `mark_fragile_ref_by_asm`.
- Pass execution:
  - `pass_ipa_asm::gate` enables the pass only when LTO/WPA and `flag_toplevel_asm_heuristics` are active.
  - `execute` runs `ipa_asm_heuristics`; the extended-asm helper is intended for separate use in the LGEN flow.

## Dependencies

- Symbol table and IPA infrastructure: `cgraph.h`, `symtab_node`, `cgraph_edge`, `ipa_ref`, `asm_node`.
- GIMPLE/tree utilities: `tree.h`, `tree-pass.h`, `walk_tree`.
- Global LTO mode flags: `flag_lto`, `flag_wpa`, `flag_ltrans`, `flag_toplevel_asm_heuristics`.

## Integration points

- Prevents later IPA/LTO stages from renaming or repartitioning symbols that top-level assembly relies on.
- Updates `symtab_node` fields such as `ref_by_asm`, `must_remain_in_tu_name`, and `must_remain_in_tu_body`, which downstream partitioning and code-generation logic consult.
- Uses dump output when enabled, so it integrates with GCC's pass-dump diagnostics.

## Risks

- `ipa_asm_heuristics` intentionally uses heuristics on raw strings, so false positives are possible; this biases toward conservatism by retaining more symbols.
- WPA cannot safely disambiguate duplicate local identifiers across partitions, which is why local handling is split between LGEN and WPA. Any change to that division risks missed references or over-retention.
- The tokenizer is simple C-like identifier scanning; architecture-specific asm syntax quirks could evade or over-trigger matches.

## Test/build signals

- The file defines a standalone IPA pass with distinct `TV_IPA_LTO_ASM` timing, indicating it should show up in pass dumps and timing reports.
- Optional `dump_file` logging around discovered identifiers provides direct observability in compiler dump-based tests.
- The dual factory functions for LGEN and WPA signal intended testing across both LTO phases rather than only non-LTO compilation.
