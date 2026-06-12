# Research: sources/gcc/gcc/fortran/trans-common.cc

## Purpose
`trans-common.cc` lowers Fortran `COMMON` blocks and `EQUIVALENCE` sets into GCC backend declarations. Its job is to compute storage layout for shared and overlaid variables, represent those layouts as `RECORD_TYPE` or `UNION_TYPE` aggregates, create field-backed frontend symbols, merge overlapping initializers when necessary, and preserve enough metadata for later dependency and symbol emission stages.

## Important APIs/data structures
- `segment_info` is the central local data structure. Each node records a `gfc_symbol`, its byte `offset`, its byte `length`, a provisional or final `field` `tree`, and a `next` link. A segment list models one equivalence-connected storage region.
- `current_segment` is a module-global working list used while expanding a single equivalence-connected component.
- `gfc_map_of_all_commons` caches already-built common block declarations by mangled identifier so repeated program units can reuse and, if necessary, enlarge a declaration.
- Layout builders include `get_segment_info`, `add_segments`, `build_field`, `get_init_field`, and `create_common`.
- Equation/offset machinery includes `element_number`, `calculate_offset`, `new_condition`, `confirm_condition`, `add_condition`, `find_equivalence`, `add_equivalences`, `align_segment`, and `apply_segment_offset`.
- Top-level drivers are `translate_common`, `finish_equivalences`, `named_common`, and exported `gfc_trans_common`.

## Control flow
`gfc_trans_common` is the entry point. It translates blank common first, then traverses named common blocks, then handles leftover local or module equivalence groups, and finally calls `gfc_commit_symbols`.

For one common block, `translate_common` walks the linked symbol list in declaration order. For each symbol it either verifies an already-introduced equivalenced symbol is still at the expected aligned position or starts a fresh `segment_info` with `get_segment_info`. It then expands the connected equivalence component through `add_equivalences`, which repeatedly scans namespace equivalence lists until no new linked symbol is discovered. During expansion, `find_equivalence` marks used equations, merges attributes for conflict checking, and feeds `add_condition`; that routine either inserts a newly solved symbol with `new_condition` or validates an existing positional equation with `confirm_condition`.

Once a segment is fully known, `translate_common` optionally computes padding with `align_segment`, applies that shift to all newly found nodes, merges them into the whole common-block list via `add_segments`, and advances the running offset. After all symbols are processed it calls `create_common`.

`create_common` chooses `UNION_TYPE` when any equivalence was seen, otherwise `RECORD_TYPE`. It may call `get_init_field` first to collapse overlapping initializers into a single byte-array field, then runs `build_field` on each segment entry, finalizes record layout, creates storage via either `build_common_decl` or `build_equiv_decl`, attaches an aggregate constructor if initialized, and finally creates per-symbol `VAR_DECL`s whose value expressions are `COMPONENT_REF`s into the shared storage object.

`finish_equivalences` handles unused equivalence sets not attached to a `COMMON` block. It seeds a new segment from an unused equivalence root, expands and aligns it, optionally synthesizes a pseudo-common header for module equivalence storage, and reuses `create_common` to materialize the declaration.

## Dependencies
- GCC backend facilities: `tree`, declaration builders, record layout helpers, constructor vectors, alignment helpers, symbol-table/offloading APIs, and TLS helpers.
- Fortran frontend structures: `gfc_symbol`, `gfc_expr`, `gfc_equiv`, `gfc_namespace`, `gfc_common_head`, `gfc_array_ref`, `gfc_ref`, `symbol_attribute`, and symbol-tree traversal support.
- Constant and type translation helpers: `gfc_conv_const_charlen` from `trans-const.h`, `gfc_sym_type`, `gfc_typenode_for_spec`, `gfc_conv_initializer`, `gfc_finish_decl_attrs`, `gfc_check_conflict`, and namespace/common helpers from surrounding frontend code.
- `target-memory.h` is a specific dependency for `gfc_merge_initializers`, which this file uses when overlapping equivalence initializers must be byte-merged into one synthetic field.
- OpenMP/offloading infrastructure appears in `build_common_decl` through `OMP_CLAUSE_DEVICE_TYPE`, `symtab_node::get_create`, `offload_vars`, and threadprivate TLS configuration.

## Integration points
- Exported `gfc_trans_common` is declared in `trans.h` and invoked from `trans-decl.cc` in multiple declaration-generation paths, which means common/equivalence storage must be built before other codegen can safely reference `backend_decl`s.
- `build_common_decl` shares attribute semantics with `trans-decl.cc`; the source comment explicitly says both places must be kept synchronized for GNU attributes and OpenMP handling.
- `gfc_conv_const_charlen` from `trans-const.cc` is used to force character-length backend state before byte-size calculations for character variables in equivalence layouts.
- The per-symbol `backend_decl` assignments created here become the integration point for later expression lowering: uses of a Fortran symbol elsewhere in the frontend resolve to the component reference synthesized in this file.

## Risks
- The equivalence layout algorithm is stateful and depends on `current_segment`, `used` flags on equivalence nodes, and `equiv_built` bits on symbols; stale or mismanaged state can silently distort layout.
- Offset calculations assume constant subscripts and substring bounds. `get_mpz`, `element_number`, and `calculate_offset` emit internal errors or frontend errors when assumptions fail, so malformed inputs or missed earlier validation could crash or miscompile.
- Alignment handling is subtle. `align_segment` can report impossible alignment constraints, while `translate_common` may inject padding that changes block size and user-visible warnings. Any mistake here affects ABI compatibility.
- Overlapping initializer merging is byte-oriented. If `gfc_merge_initializers` or field sizing disagrees with target layout rules, the synthesized char-array field could encode incorrect initial data.
- Reuse of common declarations across program units is intentionally permissive for blank common and warning-based for named common size mismatches. That means inconsistent source can still produce output with only diagnostics, which is standard-sensitive.
- OpenMP/OpenACC attribute support is partial: some clauses explicitly diagnose as unimplemented, and offload bookkeeping is intertwined with symbol creation.

## Test/build signals
- This file should compile-cleanly only when GCC middle-end declaration/layout APIs, Fortran symbol structures, and offloading headers agree; build failures here usually indicate cross-subsystem interface drift.
- Existing diagnostics are strong test signals: inconsistent equivalence rules, bad array reference kinds in equivalence objects, alignment violations, unsupported `!$OMP allocate` on common variables, and unsupported `OMP GROUPPRIVATE` / `DECLARE TARGET LOCAL` cases.
- Warning-producing behavior is also significant: named common size mismatch warnings and `-Walign-commons` padding warnings reflect layout decisions and should be regression-tested when touching ordering or alignment code.
- Functional tests should cover blank common, named common across multiple program units, local/module equivalence groups, overlapping initialized equivalence storage, character entities, array-element equivalence offsets, threadprivate commons, and offload attributes.
