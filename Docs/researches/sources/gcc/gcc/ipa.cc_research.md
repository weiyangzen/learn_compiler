# Research: sources/gcc/gcc/ipa.cc

## Purpose
This file holds several core IPA maintenance and synthesis routines that do not belong to one specialized optimization. It covers unreachable symbol removal, variable flag discovery, generation and merging of static constructor/destructor wrapper functions, and a single-use dataflow pass for variables.

## Important APIs/Data Structures
The largest entry point is `symbol_table::remove_unreachable_nodes`, which performs mark-and-sweep style pruning over functions and variables.

Supporting helpers for that pass include:

- `enqueue_node`
- `possible_inline_candidate_p`
- `process_references (symtab_node *, ...)`
- `walk_polymorphic_call_targets`
- `update_inlined_to_pointer`
- `has_addr_references_p`
- `is_indirect_call_target_p`

Variable-flag analysis revolves around:

- `process_references (varpool_node *, ...)`
- `set_readonly_bit`
- `set_writeonly_bit`
- `clear_addressable_bit`
- `ipa_discover_variable_flags`

Static ctor/dtor synthesis uses:

- `cgraph_build_static_cdtor`
- `cgraph_build_static_cdtor_1`
- `build_cdtor`
- `build_cxa_dtor_registrations`
- `build_cdtor_fns`
- `build_cxa_atexit_fns`
- `ipa_cdtor_merge`

Single-use dataflow uses:

- `meet`
- `propagate_single_user`
- `ipa_single_use`

Pass wrappers are provided for `ipa_cdtor_merge` and `ipa_single_use`.

## Control Flow
`remove_unreachable_nodes` is the dominant control-flow engine. It initializes a queue encoded through `symtab_node::aux`, seeds it with obviously reachable symbols, symbols referenced by asm, and declarations needed for inlining or devirtualization, then repeatedly processes either reachable nodes or boundary nodes. Reachable nodes propagate through references, direct callees, potential polymorphic call targets, clone/origin relationships, default-version groups, and SIMD clone sets. Boundary nodes preserve just enough connectivity to keep alias targets, thunks, and externally referenced declarations analyzable.

After the worklist empties, the pass sweeps functions and variables:

- fully unreachable functions are removed
- boundary-only functions lose bodies unless clone materialization still needs them
- fully unreachable variables are removed, and boundary-only variables may lose initializers while preserving foldable constructors when useful

It then recalculates `address_taken` and promotes functions to `local` when remaining references prove that safe.

`ipa_discover_variable_flags` performs a narrower fixed analysis over explicit variable references. It recursively walks alias users, determines whether a variable is still addressable, readonly, or writeonly, updates all aliases consistently via `call_for_symbol_and_aliases`, and can request another unreachable-symbol cleanup if removing references made more symbols dead.

Ctor/dtor support has two modes. `ipa_cdtor_merge` first records static constructors and destructors. On targets without native ctor/dtor sections, or when LTO chooses to merge them anyway, helper routines sort by priority and TU order, build wrapper bodies, and create synthetic functions via `cgraph_build_static_cdtor_1`. On targets using `__cxa_atexit`, the file synthesizes constructor wrappers that register destructors with `__cxa_atexit` and `__dso_handle`.

`ipa_single_use` is a worklist dataflow over defined variables with explicit refs. It tracks a small lattice in `single_user_map`: no fact yet, one owning function, or `BOTTOM` meaning multiple possible users. Changes propagate through alias relationships and variable-to-variable references until a fixed point is reached, after which variables with a stable single owner get `used_by_single_function = true`.

## Dependencies
This file depends on:

- the symbol table, callgraph, and varpool infrastructure
- devirtualization helpers from `ipa-utils.h`
- function summary/profile hooks from `ipa-fnsummary.h`, `ipa-cp.h`, and `ipa-prop.h`
- GIMPLE construction and gimplification
- target hooks and collect2 conventions for ctor/dtor handling
- debug hooks for late-decl removal reporting

It also uses `build_type_inheritance_graph`, so reachability analysis is coupled to the current class-hierarchy view before devirtualization-related reachability is decided.

## Integration Points
`remove_unreachable_nodes` is a global cleanup step that directly affects later IPA passes, LTO streaming, clone materialization, and debug info retention.

`ipa_discover_variable_flags` is called from the whole-program visibility path and provides better alias/reference precision for later optimization.

The ctor/dtor builders integrate GCC middle-end declarations with collect2, native ctor/dtor section support, and `__cxa_atexit`-based runtime registration.

`ipa_single_use` feeds later optimizations that can special-case variables known to be owned by exactly one function.

## Risks
The reachability pass uses a compact but fragile `aux` state machine with sentinel values `1` and `2`. That is efficient, but it makes accidental interference from other aux-using code dangerous.

Clone/body preservation is subtle. The file tries to keep just enough unreachable material alive for inline clones, non-inline clones, and offline copies; mistakes there can either leak dead bodies or break later materialization.

Ctor/dtor synthesis depends on target conventions, priority ordering, TU-order assumptions via `DECL_UID`, and naming rules recognized by collect2. Those assumptions are practical but not especially abstract.

The single-use analysis is intentionally conservative. Variables with non-explicit refs immediately drop to `BOTTOM`, so downstream consumers must treat the flag as a strong positive fact, not as a complete ownership model.

## Test/Build Signals
The file provides several internal validation signals:

- `timevar_push/pop (TV_IPA_UNREACHABLE)` around the largest pass
- checking assertions for clone, COMDAT, and map invariants
- `dump_file` traces for reclaimed symbols, variable-flag changes, and single-use discoveries
- pass registrations for `cdtor` and `single-use`

No targeted tests were run in this workspace. The practical regression surface is broad: unreachable-symbol cleanup, devirtualization reachability, ctor/dtor emission, LTO, and variable-reference optimization tests all exercise this file.
