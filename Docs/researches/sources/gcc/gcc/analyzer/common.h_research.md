# Research: sources/gcc/gcc/analyzer/common.h

## Purpose

`common.h` is the analyzer's umbrella header for shared types, utility declarations, and low-level infrastructure contracts. It establishes the common vocabulary used across the analyzer by forward-declaring most major analyzer classes, defining small utility data structures that are reused broadly, and exposing helper APIs for diagnostics, tree handling, offsets, logging, known-function modeling, path bifurcation, hashing, and analyzer event publication.

## Important APIs/Data Structures

- `path_var` pairs a GCC `tree` with a stack-depth discriminator so path-sensitive state can distinguish locals across recursive or nested call stacks.
- `region_offset` models an address within a region as either a concrete bit offset or a symbolic byte offset. Its constructors (`make_concrete`, `make_symbolic`, `make_byte_offset`) and query helpers (`concrete_p`, `symbolic_p`, `get_concrete_byte_offset`, `calc_symbolic_*`) make it a core bridge between memory modeling and symbolic value reasoning.
- `known_function`, `builtin_known_function`, `internal_known_function`, and `pure_known_function_with_default_return` define the extensibility surface for function-call modeling. The interface splits precondition checking from pre-call and post-call effects.
- `diagnostic_state` carries minimal path-specific state for diagnostics, especially the region associated with a problematic value.
- `custom_edge_info` and `path_context` define the escape hatch for non-standard control-flow edges such as rewinds, bifurcations, and modeled multi-outcome calls.
- Utility declarations such as `compare_constants`, `strip_types`, `remove_ssa_names`, `tree_to_json`, `bit_offset_to_json`, `get_ssa_default_def`, and the `is_*call_p` predicates are shared service entry points for many analyzer subsystems.
- `consolidation_map<T>` is a generic ownership-plus-interning helper for canonicalized analyzer objects. It matters because other analyzer subsystems rely on pointer identity after consolidation.
- `member_function_hash_traits` and `pod_hash_traits` provide standardized hashing adapters for analyzer data structures used in GCC hash tables.
- The `gcc::topics::analyzer_events` message structs (`on_tu_finished`, `on_ana_init`, `on_frame_popped`) define analyzer lifecycle integration points for plugins and internal subscribers.

## Control Flow

This header contains very little runtime control flow; its main role is interface definition. The executable behavior that does exist is narrow and intentional:

- `useful_location_p` filters out `UNKNOWN_LOCATION`.
- `path_var` and `region_offset` provide cheap inline predicates and accessors that enforce representation invariants with `gcc_assert`.
- `known_function` subclasses define virtual hooks that downstream code calls during call simulation.
- `custom_edge_info` and `path_context` invert control: the analyzer engine invokes these hooks when it needs custom edge creation, state/model adjustment, event emission, or path termination.
- `consolidation_map<T>` centralizes lifetime management for interned instances and ensures deterministic destruction by deleting owned objects in its destructor.
- Analyzer topic subscriber methods are empty virtual hooks by default, so event handling is opt-in and late-bound.

## Dependencies

- GCC core headers: `tree.h`, `gimple.h`, `basic-block.h`, `function.h`, `bitmap.h`, `value-range.h`, `tristate.h`, and diagnostic/json infrastructure.
- STL-like containers via GCC's `system.h` inclusion configuration.
- Analyzer-internal types are mostly forward-declared here instead of included, which keeps the header central but avoids full dependency fan-in at declaration time.
- The header depends on GCC-wide facilities such as `pretty_printer`, `location_t`, `json`, `label_text`, and plugin/topic infrastructure under `gcc::topics`.

## Integration Points

- Any analyzer component that needs shared type names, tree helpers, offset utilities, logging hooks, or function-model registration depends on this header.
- Constraint reasoning integrates through the forward declarations of `constraint_manager`, `equiv_class`, `bounded_ranges`, and `bounded_ranges_manager`, plus the exported `compare_constants` helper.
- Call modeling integrates through `register_known_functions*`, `known_function_manager`, and the `known_function` class hierarchy.
- Diagnostic generation integrates through `diagnostic_state`, JSON conversion helpers, and label-text helpers.
- Plugin and subsystem extension integrates through `gcc::topics::analyzer_events::on_ana_init` and related subscriber hooks.
- Build-time feature gating integrates through `#if !ENABLE_ANALYZER`, which exposes `sorry_no_analyzer()` when the analyzer is disabled.

## Risks

- This file is a high-coupling nexus. Small signature changes can ripple across many analyzer translation units.
- The large forward-declaration set must remain synchronized with actual class hierarchies; stale declarations would fail late and broadly.
- `region_offset` mixes concrete and symbolic addressing in one type. Callers must respect the `concrete_p`/`symbolic_p` split or hit assertions.
- `known_function` hooks are intentionally permissive; incorrect subclass implementations can silently distort analyzer state transitions.
- Template helpers like `consolidation_map<T>` assume stable hashing/equality contracts from their element types. Violations would break canonicalization semantics.

## Test/Build Signals

- `common.h` itself contains no selftests, so validation is mostly indirect through the many analyzer units that include it.
- The header is designed to compile in both analyzer-enabled and analyzer-disabled builds, signaled by the `ENABLE_ANALYZER` conditional and the fallback `sorry_no_analyzer()` declaration.
- Extensive use of `gcc_assert` in inline helpers indicates that checking builds are expected to catch representation misuse early.
