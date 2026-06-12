# Research: sources/gcc/gcc/tree-dfa.h

## Purpose

`tree-dfa.h` is a compact public header for GCC tree-level data-flow helpers. It exposes the small set of DFA/SSA utility routines implemented in `tree-dfa.cc`: statement-UID renumbering, variable/statistics dumping, SSA default-definition access, reference-base decomposition, abnormal-SSA handling, and declaration-enumeration dumping. Compared with `tree-data-ref.h`, this header is intentionally narrow and utility-oriented.

## Important APIs and Data Structures

- Statement numbering APIs:
  - `renumber_gimple_stmt_uids_in_block`
  - `renumber_gimple_stmt_uids`
  - `renumber_gimple_stmt_uids_in_blocks`
  These functions define the public renumbering surface for GIMPLE statement IDs.
- Dump/debug APIs:
  - `dump_variable`
  - `debug_variable`
  - `dump_dfa_stats`
  - `debug_dfa_stats`
  - `dump_enumerated_decls`
  These are the inspection points for DFA/SSA state and declaration ordering.
- SSA default-definition APIs:
  - `ssa_default_def`
  - `set_ssa_default_def`
  - `get_or_create_ssa_default_def`
  Together they provide the public contract for managing per-function default SSA definitions.
- Reference-analysis APIs:
  - `get_ref_base_and_extent`
  - `get_ref_base_and_extent_hwi`
  - `get_addr_base_and_unit_offset_1`
  - `get_addr_base_and_unit_offset`
  These expose two related decomposition models: full bit-size/extent reasoning and stricter constant byte-offset reasoning.
- Abnormal-SSA helpers:
  - `stmt_references_abnormal_ssa_name`
  - `replace_abnormal_ssa_names`
  These allow passes to detect and sanitize uses tied to abnormal PHIs.

## Control Flow

- The header itself contains no executable logic, but its declarations outline a typical lifecycle:
  - renumber statements if a pass has structurally changed the function,
  - inspect or update SSA default defs,
  - decompose references or addresses when alias/object-range reasoning is needed,
  - sanitize abnormal SSA uses when motion or duplication requires it,
  - and dump diagnostics for debugging or regression analysis.
- The interface is deliberately split between mutation-oriented functions (`set_ssa_default_def`, `replace_abnormal_ssa_names`, renumbering routines) and pure query/inspection helpers (`ssa_default_def`, `get_ref_base_and_extent*`, abnormal-SSA detection, dump functions).

## Dependencies

- The API assumes GCC core IR types and services: `function`, `basic_block`, `tree`, `gimple`, `poly_int64`, `HOST_WIDE_INT`, and `dump_flags_t`.
- It depends conceptually on the presence of GIMPLE SSA form, CFG/basic-block structure, and tree reference encodings such as `MEM_REF`, `COMPONENT_REF`, and array references, even though those details live in the implementation file.
- The header also exposes the optional `valueize`-based variant `get_addr_base_and_unit_offset_1`, signaling dependency on callers that can substitute known constants for SSA names.

## Integration Points

- Middle-end passes include this header when they need common DFA/SSA services without pulling in the heavier data-reference dependence interface.
- Consumers that need stable dump output or debugging instrumentation integrate through the dump/debug declarations here.
- Passes that manipulate or query entry definitions for variables integrate through the SSA default-def API rather than reaching into function internals directly.
- Alias and memory-reference clients integrate through the decomposition helpers when they need a normalized base object plus offset/extent summary.

## Risks

- The interface is small, but several functions are semantically central. Incorrect use of `set_ssa_default_def` or failure to renumber statements after transformations can destabilize later passes in non-obvious ways.
- The decomposition helpers return partial or null information for unsupported forms; callers must treat those results conservatively.
- The abnormal-SSA rewrite helper mutates the statement stream. Clients must account for inserted temporaries and any required follow-up maintenance.

## Test/Build Signals

- The presence of dedicated dump and debug functions is a strong signal that the intended validation path is textual compiler dumps rather than only silent internal state changes.
- The paired query/mutation APIs for SSA default defs and abnormal-SSA handling imply that checking builds and pass-level regression tests should exercise both steady-state inspection and transformation paths.
- The split between `get_ref_base_and_extent` and the stricter `*_hwi` / `get_addr_base_and_unit_offset*` helpers gives natural positive and negative test surfaces for exact versus non-exact reference forms.
