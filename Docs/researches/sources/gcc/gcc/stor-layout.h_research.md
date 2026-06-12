# Research: sources/gcc/gcc/stor-layout.h

## Purpose
`stor-layout.h` is the public declaration surface for GCC's storage-layout subsystem. It exposes the entry points that frontends and other middle-end code use to compute type and declaration sizes, alignments, machine modes, record layouts, and canonical size-related helper types.

## Important APIs/Data Structures
- Declaration layout: `layout_decl(tree, unsigned)` and `relayout_decl(tree)`.
- Type layout: `layout_type(tree)`, `compute_record_mode(tree)`, and `compute_array_mode(tree)`.
- Record layout helpers: `start_record_layout`, `place_field`, `finish_record_layout`, `finish_bitfield_layout`, `normalize_rli`, `rli_size_so_far`, and `rli_size_unit_so_far`.
- Position conversion helpers: `bit_from_pos`, `byte_from_pos`, `pos_from_bit`, and `normalize_offset`.
- Type construction helpers: `make_signed_type`, `make_unsigned_type`, `make_fract_type`, `make_accum_type`, and the convenience macros that specialize signed/unsigned/saturating fixed-point variants.
- Size/mode helpers: `mode_for_size_tree`, `bitwise_type_for_mode`, `bitwise_mode_for_size`, `variable_size`, `min_align_of_type`, `initialize_sizetypes`, and `finalize_size_functions`.

## Control Flow
- The header itself is declarative, but the exposed API implies the expected workflow: initialize sizetypes, build or complete a `tree`, lay out its type, lay out dependent declarations, and finalize deferred size helpers near the end of compilation.
- Aggregate callers can explicitly manage record layout through `start_record_layout` -> `place_field` -> `finish_record_layout`, rather than relying only on `layout_type`.
- Re-layout support through `relayout_decl` indicates that some consumers recompute declaration properties after attributes or context have changed.

## Dependencies
- The interface assumes GCC core tree types such as `tree`, `record_layout_info`, `machine_mode`, `opt_machine_mode`, `poly_uint64`, and `signop` are already defined by including code.
- Several declarations depend on target mode abstractions and aggregate-layout state that are defined elsewhere in GCC internals rather than in this header.

## Integration Points
- Frontends include this header to lay out language-level declarations and aggregate types.
- Backend and ABI-sensitive code can query `mode_for_size_tree`, `bitwise_type_for_mode`, and `min_align_of_type` when choosing representations.
- Builtin type setup uses `initialize_sizetypes` and the signed/unsigned type constructors early in compiler startup.

## Risks
- The API exposes many low-level entry points whose correct sequencing matters; using record-layout functions out of order would produce invalid offsets or incomplete type metadata.
- Several calls are intentionally one-shot or stateful, especially `layout_decl`, `layout_type`, and deferred-size handling, so misuse can create stale tree fields unless `relayout_decl` is used correctly.
- Because the surface is target-sensitive, downstream callers cannot treat results as platform-independent.

## Test/Build Signals
- The presence of both initialization and finalization hooks (`initialize_sizetypes`, `finalize_size_functions`) signals build-order constraints that bootstrap and language frontend tests indirectly verify.
- The header's wide use across GCC means compile-time breakage from signature drift is an immediate integration signal.
