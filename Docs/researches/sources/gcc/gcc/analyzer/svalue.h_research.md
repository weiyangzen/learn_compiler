# Research: sources/gcc/gcc/analyzer/svalue.h

## Purpose
Declares the analyzer’s symbolic value hierarchy. `svalue` models abstract values flowing through the region model, while the many subclasses encode concrete categories such as constants, pointers to regions, symbolic arithmetic, slices of memory, widening summaries, conjured unknowns, and deterministic summaries for `asm` and `const` functions. The header also defines the keys and hashing hooks that let `region_model_manager` uniquify these values.

## Important APIs/data structures
- `enum svalue_kind` with 18 concrete kinds from `SK_REGION` through `SK_CONST_FN_RESULT`
- Base class `class svalue : public symbol`
- Core base APIs:
  - `tree get_type () const`
  - `virtual enum svalue_kind get_kind () const = 0`
  - `void print (...) const`
  - `void dump_to_pp (...) const = 0`
  - `label_text get_desc (...) const`
  - `std::unique_ptr<json::value> to_json () const`
  - `make_dump_widget (...) const`
  - downcast hooks such as `dyn_cast_region_svalue`, `dyn_cast_constant_svalue`, etc.
  - semantic helpers such as `maybe_get_constant`, `maybe_get_region`, `maybe_undo_cast`, `unwrap_any_unmergeable`, `can_merge_p`, `live_p`, `involves_p`, `extract_bit_range`, `maybe_fold_bits_within`, `all_zeroes_p`, `maybe_print_for_user`, `maybe_get_type_from_typeinfo`, `maybe_get_value_range`
- Concrete subclasses declared here:
  - `region_svalue`
  - `constant_svalue`
  - `unknown_svalue`
  - `poisoned_svalue` plus `enum class poison_kind`
  - `setjmp_svalue` plus `struct setjmp_record`
  - `initial_svalue`
  - `unaryop_svalue`
  - `binop_svalue`
  - `sub_svalue`
  - `repeated_svalue`
  - `bits_within_svalue`
  - `unmergeable_svalue`
  - `placeholder_svalue`
  - `widening_svalue`
  - `compound_svalue`
  - `conjured_purge`
  - `conjured_svalue`
  - `asm_output_svalue`
  - `const_fn_result_svalue`
- Each uniquified subclass exposes a `key_t` with `hash`, equality, and empty/deleted sentinels
- Template hooks:
  - `is_a_helper<const ... *>`
  - `default_hash_traits<...::key_t>`

## Control flow
This header mainly defines interfaces and representation. The important structural flow is:
1. A client obtains or creates an `svalue` via a manager using subclass `key_t` data.
2. Consumers discriminate by `svalue_kind` or `dyn_cast_*`.
3. Traversal is abstracted by `accept (visitor *)`.
4. Liveness, folding, merging, and value-range reasoning dispatch through virtual methods, with the base class providing generic entry points.

Subclass responsibilities are explicit in the vtable:
- printing and dump-widget rendering
- visitor traversal
- implicit liveness
- bit-range folding
- optional value-range extraction

## Dependencies
- Includes `analyzer/symbol.h`, `analyzer/store.h`, `analyzer/program-point.h`, `text-art/widget.h`
- Uses GCC IR types and analyzer types extensively: `tree`, `gimple`, `region`, `supernode`, `value_range`, `bit_range`, `concrete_binding_map`, `visitor`, `region_model`, `region_model_manager`, `model_merger`
- `using namespace ana;` and `using text_art::dump_widget_info` leak namespace choices into includers

## Integration points
- Central contract between region modeling and analyzer symbolic reasoning
- `region_model_manager` is expected to uniquify nearly all subclasses via their `key_t`
- `visitor` implementations can walk nested symbols without knowing concrete storage layout
- Range reasoning plugs into GCC’s `value_range` infrastructure
- `compound_svalue` bridges store-like concrete bindings into an `svalue` context
- `conjured_svalue`, `asm_output_svalue`, and `const_fn_result_svalue` preserve identity for otherwise unknown values so state machines and constraints can still attach state
- `setjmp_svalue` and `unmergeable_svalue` support control-flow-sensitive modeling that must resist normal state merging

## Risks
- The hierarchy is broad and highly coupled; adding a new `svalue_kind` requires synchronized updates across dumps, comparisons, visitors, hashing, and manager creation logic
- Several `key_t` types use sentinel pointer values via casts; misuse would be hard to diagnose
- `compound_svalue::key_t::hash` intentionally omits the map pointer content and relies on equality for correctness, which can increase hash collisions
- `unknown_svalue` and `poisoned_svalue` are documented as singleton-like per type and unable to carry associated state; consumers that forget this can create incorrect state-machine assumptions
- `asm_output_svalue` and `const_fn_result_svalue` cap tracked inputs at `MAX_INPUTS == 2`, so determinism/precision is intentionally truncated
- `placeholder_svalue` is unmanaged and intended for selftests only; production use would bypass manager invariants

## Test/build signals
- Large, high-centrality analyzer header guarded by `GCC_ANALYZER_SVALUE_H`
- Extensive use of `gcc_assert` in constructors documents invariants such as non-null regions, constant-only constants, no stateful wrappers around singleton unknowns/poisons, and non-nested `compound_svalue`
- The presence of selftest-only `placeholder_svalue` suggests dedicated tests exist elsewhere, though not in this file
- Any ABI or declaration mistake here would have wide build impact across analyzer sources
