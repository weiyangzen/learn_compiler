# Research: sources/gcc/gcc/ipa-polymorphic-call.cc

## Purpose
This source implements GCC’s analysis of polymorphic call context for devirtualization. It tries to recover the most specific outer object type and subobject offset associated with an `OBJ_TYPE_REF` or related receiver expression, tracks whether that knowledge is exact, speculative, derived, dynamic, or construction-phase-only, and refines or weakens the context as control/data-flow evidence accumulates.

## Important APIs/data structures
- `contains_polymorphic_type_p` and `possible_placement_new`: cheap structural predicates used to decide whether a type participates in polymorphic reasoning and whether placement-new style reinterpretation must be conservatively allowed.
- `ipa_polymorphic_call_context`: the main abstract state. Important fields visible through method behavior are `outer_type`, `offset`, `speculative_outer_type`, `speculative_offset`, `maybe_derived_type`, `speculative_maybe_derived_type`, `maybe_in_construction`, `dynamic`, and `invalid`.
- Context construction and serialization methods: `set_by_decl`, `set_by_invariant`, constructors from invariant/tree+statement context, `dump`, `debug`, `stream_out`, `stream_in`.
- Context refinement methods: `restrict_to_inner_class`, `get_dynamic_type`, `combine_with`, `meet_with`, `make_speculative`, `possible_dynamic_type_change`, `equal_to`, `combine_speculation_with`, `meet_speculation_with`, `speculation_consistent_p`.
- SSA/helper logic: `walk_ssa_copies` follows trivial assignments/PHIs to a canonical base expression.
- Type-change detection support: `struct type_change_info`, `noncall_stmt_may_be_vtbl_ptr_store`, `extr_type_from_vtbl_ptr_store`, `record_known_type`, `check_stmt_for_type_change`, and `csftc_abort_walking_p`.

## Control flow
The file has three major flows. First, it constructs an initial static context from declarations, invariants, or SSA-walked receiver expressions. That path strips copy-like SSA layers, accumulates pointer offsets, and, when it reaches a declaration or invariant address, records the outer object type and an initial “maybe in construction” conservative flag.

Second, `get_dynamic_type` optionally performs a backward memory-SSA/alias walk from the call or the vptr load that feeds it. It searches for constructor calls or vtable-pointer stores that can prove a more precise dynamic type for the receiver. The walk records exact type changes when possible, marks uncertainty when arbitrary calls or unanalyzed stores are seen, and uses a bounded speculation counter (`param_max_speculative_devirt_maydefs`) to avoid pathological alias walks.

Third, the context object provides lattice-like update operations. `combine_with` strengthens knowledge when two contexts both hold, invalidating the state if they provably conflict. `meet_with` weakens the context so it remains safe for either alternative. Separate speculative combiners preserve likely-but-not-proved dynamic type information when exact tracking is lost. `restrict_to_inner_class` normalizes outer object knowledge down to the polymorphic subobject relevant to the actual call target type.

## Dependencies
- GCC middle-end IR and analysis infrastructure: `tree`, `gimple`, SSA form, alias oracle/`ao_ref`, Memory SSA vdefs, CFG block/origin metadata.
- Devirtualization/type helpers: `polymorphic_type_binfo_p`, `BINFO`, ODR comparison helpers (`types_odr_comparable`, `types_same_for_odr`, `types_must_be_same_for_odr`), vtable lookup helpers, constructor/destructor predicates.
- Streaming/LTO support through `output_block`, `lto_input_block`, `data_in`, and tree streaming helpers.
- Callgraph and IPA headers (`cgraph.h`, `ipa-utils.h`) plus thunk/symbol-summary support.

## Integration points
- Used by devirtualization and speculative devirtualization passes to decide whether a virtual call can be mapped to a smaller target set or a direct/speculative target.
- Consumes `OBJ_TYPE_REF` structure, constructor/destructor identification, alias walks, and vtable metadata produced elsewhere in GCC.
- Serialization functions allow the context to participate in LTO/WPA flows when devirtualization information must cross partition boundaries.
- The context merge/meet APIs are designed for consumers that propagate receiver information through multiple control-flow predecessors, cloned contexts, or inlining-derived facts.

## Risks
- The analysis is intentionally conservative around placement new, unknown stores, and alias-walk budget exhaustion; those cases can silently degrade devirtualization quality rather than proving unsound targets.
- `combine_with` can invalidate a context when offsets/types disagree under ODR-comparable assumptions. If upstream facts are over-precise or malformed, target sets may collapse to “invalid” and suppress useful optimization.
- `get_dynamic_type` depends on recognizable vptr loads/stores and constructor patterns. PRE, transformed SSA, or unusual lowering can prevent pattern matching and force fallback speculation.
- The comments document assumptions about constructor/destructor ordering and vtable writes. Front-end or lowering changes that violate those assumptions would undermine soundness.
- Speculation maintenance is not a pure lattice in all branches; some inconsistent speculative combinations are dropped wholesale.

## Test/build signals
- The file is part of GCC proper, so successful compiler builds only prove interface consistency. Behavioral confidence needs devirtualization-focused tests.
- Useful regression signals include virtual-call devirtualization under normal construction, inlined ctor/dtor sequences, multiple inheritance/subobject offsets, placement-new edge cases, and scenarios with alias-walk budget exhaustion.
- LTO tests should cover `stream_out`/`stream_in` preservation of exact and speculative context state.
- Dump-driven tests can validate `dump` output and speculative/invalidation transitions when `-fdump-ipa-*` style diagnostics are used.
