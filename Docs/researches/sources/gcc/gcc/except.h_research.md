# Research: sources/gcc/gcc/except.h

## Purpose
`except.h` is GCC's public exception-handling interface for the middle end and backend. It defines the EH region tree, landing pads, catch/filter metadata, per-function EH status, public creation/query helpers, and iteration macros used by the rest of the compiler to reason about exception regions.

## Important APIs/data structures
- `enum eh_region_type` defines the four region kinds:
  - `ERT_CLEANUP`
  - `ERT_TRY`
  - `ERT_ALLOWED_EXCEPTIONS`
  - `ERT_MUST_NOT_THROW`
- `eh_landing_pad_d` models a runtime entry point for a region:
  - tree-level `post_landing_pad`
  - RTL-level `landing_pad`
  - owning `region`
  - vector `index`
- `eh_catch_d` models one catch handler:
  - double-linked catch chain
  - `type_list`
  - assigned `filter_list`
  - dispatch `label`
- `eh_region_d` is the core tree node:
  - tree links: `outer`, `inner`, `next_peer`
  - `index`, `type`
  - type-specific union payload for try handlers, allowed-exception filters, or must-not-throw failure metadata
  - linked `landing_pads`
  - saved exception registers `exc_ptr_reg` / `filter_reg`
  - `use_cxa_end_cleanup`
- `eh_status` is per-function EH state:
  - `region_tree`
  - indexable `region_array` and `lp_array`
  - `throw_stmt_table`
  - `ttype_data`
  - target-dependent `ehspec_data`
- Public constructors and mutators:
  - `init_eh_for_function`
  - `gen_eh_region_cleanup`, `gen_eh_region_try`, `gen_eh_region_allowed`, `gen_eh_region_must_not_throw`
  - `gen_eh_region_catch`, `gen_eh_landing_pad`
  - `remove_eh_landing_pad`, `remove_eh_handler`, `remove_unreachable_eh_regions`
- Public query/expansion API:
  - region/landing-pad lookup helpers
  - builtin expanders such as `expand_builtin_eh_pointer`, `expand_builtin_eh_filter`, `expand_builtin_eh_return`
  - `current_function_has_exception_handlers`, `output_function_exception_table`, `finish_eh_generation`
- Iteration helpers:
  - `ehr_next`
  - `FOR_ALL_EH_REGION_AT`, `FOR_ALL_EH_REGION_FN`, `FOR_ALL_EH_REGION`

## Control flow
- This is a declaration-centric file rather than an algorithmic one.
- The main logical flow encoded here is:
  - tree-eh or related passes build `eh_region_d` nodes and `eh_landing_pad_d` nodes through the generator APIs;
  - later passes query and mutate the tree through lookup/removal helpers;
  - RTL expansion and assembly emission use the same structures through builtin expanders, landing-pad generation, and table emission entry points;
  - consumers can traverse the region tree pre-order with `ehr_next` and the `FOR_ALL_EH_REGION*` macros.
- `ehr_next` is the only real executable logic in the header. It implements pre-order traversal by descending to `inner`, then stepping across `next_peer`, then walking `outer` links until another peer is found.

## Dependencies
- The header forward-declares `function` and `eh_region_d` but relies on GCC core types such as `tree`, `rtx`, `gimple`, `vec`, `hash_map`, and `location_t` being available through prior includes in users.
- It is tightly coupled to both tree IR and RTL:
  - `post_landing_pad`, catch labels, and runtime type lists are tree objects.
  - `landing_pad`, saved exception registers, and EH builtins are RTL-facing.
- The `eh_status` union depends on target unwind flavor through `targetm.arm_eabi_unwinder`.

## Integration points
- This header is the contract between:
  - tree EH lowering code that creates regions,
  - RTL EH code in `except.cc` that finalizes them,
  - expansion code that accesses exception pointer/filter pseudos,
  - diagnostics/debugging code that dumps or verifies the tree.
- The throw-statement table API bridges GIMPLE throwing statements to EH landing-pad numbers before final RTL note generation.
- Iteration macros expose a stable traversal protocol for any pass that needs region-wide analysis.

## Risks
- There are no include guards for dependency order beyond the marker macro; the header assumes GCC internal types are already visible.
- Many fields have phase-specific meaning:
  - `post_landing_pad` is relevant at GIMPLE/CFG stage.
  - `landing_pad` is meaningful only after RTL landing-pad generation.
  - catch `label` is explicitly temporary until `pass_lower_eh_dispatch`.
  Misusing a field outside its valid phase would produce subtle bugs.
- `eh_region_d` mixes multiple representations in one structure. Incorrectly reading union members for the wrong `type` would be unsafe.
- The semantics of `throw_stmt_table`, `ttype_data`, and `ehspec_data` are compact and target-dependent; callers need to respect the documented conventions from the implementation.

## Test/build signals
- The API exposes dedicated debug/verification hooks: `verify_eh_tree`, `dump_eh_tree`, `debug_eh_tree`.
- Traversal macros and explicit region/landing-pad indices suggest many users depend on structural invariants; failures will typically surface as assertion failures in implementation files rather than type errors here.
- The presence of distinct emit/expand entry points for builtins, landing-pad finalization, and exception-table output indicates this header sits on multiple build-critical paths, so interface drift would break both compiler passes and target backends.
