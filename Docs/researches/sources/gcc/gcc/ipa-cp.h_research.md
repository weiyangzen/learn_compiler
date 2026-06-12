# Research: sources/gcc/gcc/ipa-cp.h

## Purpose

`ipa-cp.h` declares the core data model for GCC's interprocedural constant propagation pass (IPA-CP). The header defines the parameter lattices used to represent propagated scalar constants, aggregate fragments, polymorphic call contexts, bit masks, and value ranges, plus helper entry points that let the implementation in `ipa-cp.cc` interpret jump functions and safely materialize propagated values.

## Important APIs and Data Structures

- `template <typename valtype> struct ipcp_value_source`
  - Tracks provenance for a propagated value.
  - Stores the incoming `cgraph_edge *cs`, the source lattice value `ipcp_value<valtype> *val` when the jump function is derived from a caller value, the originating parameter index, and an aggregate offset.
  - This source chain is the basis for later benefit back-propagation and clone justification.
- `class ipcp_value_base`
  - Holds specialization economics shared by all propagated values: local and propagated time benefits plus local and propagated size costs.
  - The implementation accumulates these fields during local effect estimation and later folds them upward through source dependencies.
- `template <typename valtype> class ipcp_value`
  - Represents a single propagated lattice value.
  - Contains the actual value, the list of sources, SCC/topological bookkeeping (`dfs`, `low_link`, `scc_no`, `on_stack`, linked lists), a possible `spec_node` clone, and `self_recursion_generated_level` for recursive arithmetic derivations.
  - Exposes `add_source`, `same_scc`, and `self_recursion_generated_p`.
- `template <typename valtype> struct ipcp_lattice`
  - Generic lattice for scalar constants or polymorphic contexts.
  - Encodes TOP as no values plus no variable/bottom flags, and BOTTOM as `bottom = true`.
  - Public API:
    - `is_single_const()`
    - `set_to_bottom()`
    - `set_contains_variable()`
    - `add_value(...)`
    - `print(...)`
- `struct ipcp_agg_lattice : public ipcp_lattice<tree>`
  - Extends the generic lattice to describe one aggregate slice identified by `offset` and `size`.
  - Linked by `next`, so each parameter can carry multiple tracked aggregate fragments.
- `class ipcp_bits_lattice`
  - Single-value lattice for known-bit propagation.
  - Encodes `IPA_BITS_UNDEFINED`, `IPA_BITS_CONSTANT`, and `IPA_BITS_VARYING`.
  - Public API includes `bottom_p`, `top_p`, `constant_p`, `set_to_bottom`, `set_to_constant`, `known_nonzero_p`, `set_recipient_only`, `meet_with(...)`, and `print`.
  - Stores `m_value` and `m_mask`, where constant bits are represented by zero mask bits.
- `class ipcp_vr_lattice`
  - Value-range companion lattice backed by `value_range m_vr`.
  - Exposes `bottom_p`, `top_p`, `set_to_bottom`, `set_recipient_only`, `meet_with(...)`, `init`, and `print`.
  - Uses `m_recipient_only` to distinguish ranges that can accept propagated facts but should not serve as propagation sources.
- `class ipcp_param_lattices`
  - Groups every per-parameter abstract domain:
    - `itself`
    - `ctxlat`
    - aggregate lattice list `aggs`
    - `bits_lattice`
    - `m_value_range`
  - Also stores aggregate-wide state (`aggs_count`, `aggs_by_ref`, `aggs_contain_variable`, `aggs_bottom`) and the `virt_call` marker for type-based devirtualization opportunities.
- Free functions declared here:
  - `bool values_equal_for_ipcp_p(tree x, tree y);`
  - `static inline bool ipa_vr_supported_type_p(tree type);`
  - `bool ipa_vr_operation_and_type_effects(...)` overloads
  - `tree ipacp_value_safe_for_type(tree param_type, tree value);`

## Control Flow

- The header itself is declarative, but it makes the pass pipeline visible through the state it supports.
- A function parameter is modeled by `ipcp_param_lattices`, which starts with TOP-like scalar/context lattices plus initialized bit/range domains.
- Propagation in `ipa-cp.cc` inserts `ipcp_value` nodes into the relevant lattices via `add_value`, connecting them to caller-derived `ipcp_value_source` records.
- After propagation stabilizes, SCC and topological fields on `ipcp_value` support benefit propagation and specialization ranking.
- The same per-parameter bundle also feeds the transformation summary stage, where range and bit results are exported for later optimization stages.

## Dependencies

- Relies on GCC middle-end and IPA types that are only forward-declared or referenced here:
  - `tree`
  - `cgraph_edge`
  - `cgraph_node`
  - `sreal`
  - `widest_int`
  - `value_range`, `vrange`, `irange`, `prange`
  - `ipa_polymorphic_call_context`
  - `ipa_vr`
- The header assumes definitions from surrounding GCC headers such as `tree.h`, `cgraph.h`, `sreal.h`, and range-analysis support included by `ipa-cp.cc`.

## Integration Points

- `ipa-cp.cc` is the primary consumer and implementation unit for almost every declared type and method.
- Scalar and aggregate `tree` lattices integrate with jump-function interpretation from `ipa-prop.h`.
- `ctxlat` integrates with polymorphic call context propagation to support devirtualization decisions.
- `bits_lattice` and `ipcp_vr_lattice` integrate with later transformation summaries so downstream passes can reuse inferred bit masks and ranges.
- `ipacp_value_safe_for_type` is a key compatibility filter between discovered interprocedural constants and callee parameter types.

## Risks

- The lattice encoding is compact but non-obvious: TOP is implicit, while BOTTOM is explicit. Consumers must check flags carefully or risk misinterpreting an empty value list.
- `ipcp_value_source` uses raw linked structures and raw graph pointers; lifetime assumptions depend on IPA pass orchestration and allocator discipline.
- Aggregate tracking splits scalar, by-value aggregate, and by-reference aggregate reasoning across multiple flags, so callers must keep `aggs_bottom`, `aggs_contain_variable`, and `aggs_by_ref` synchronized.
- `m_recipient_only` in bit/range lattices is easy to misuse: a lattice may hold useful facts that are intentionally barred from being treated as a source because caller coverage is incomplete.
- Recursive propagation support (`self_recursion_generated_level`, SCC metadata) indicates that cyclic cases are first-class and need special handling; naïve consumers of `ipcp_value` would miss those invariants.

## Test/Build Signals

- The header exposes several debug-oriented APIs used by the implementation, notably `print(...)` methods and source/SCC bookkeeping, which suggests IPA-CP relies heavily on dump output for validation.
- `ipa_vr_supported_type_p` gates range propagation to supported GCC range classes, providing an early build/runtime guard against unsupported type use.
- The contract for `ipacp_value_safe_for_type` makes type safety an explicit validation point before a propagated constant is accepted.
