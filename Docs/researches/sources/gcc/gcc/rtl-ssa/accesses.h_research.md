# Research: sources/gcc/gcc/rtl-ssa/accesses.h

## Purpose
- Defines the core RTL SSA access model: resources, uses, definitions, clobbers, sets, phi nodes, and lookup/result wrappers.
- Encodes how SSA access objects are stored compactly and traversed in reverse postorder, including special handling for debug uses, phi uses, and grouped clobbers.

## Important APIs/Data Structures
- `resource_info`: names a tracked resource as either memory or a register, plus the relevant mode.
- `access_info`: common base for every tracked access, with flags for artificial accesses, call clobbers, live-out markers, subregs, address uses, and temporary objects.
- `use_info`: links a use to either an `insn_info` or `phi_info`, records its defining `set_info`, and partitions use lists into nondebug-insn, debug-insn, and phi sections.
- `def_info`: common definition base with reverse-postorder def chains and optional splay-tree roots.
- `clobber_info` and `clobber_group`: represent useless definitions and compress adjacent clobbers into searchable groups.
- `set_info`: useful definitions with attached use lists and an optional use splay tree.
- `phi_info`: `set_info` subtype for EBB phi nodes with per-edge `use_info` inputs and stable phi UIDs.
- `def_node`, `set_node`, `clobber_group`, `def_splay_tree`, `def_mux`, `def_lookup`, `use_lookup`: compact search-layer types for locating definitions and uses around a program point.

## Control Flow
- The file itself is declarative, but the comments define the expected ordering invariants used by the implementation:
- Definitions of each resource form reverse-postorder lists, optionally augmented by splay trees.
- Uses of each `set_info` are partitioned into nondebug instruction uses, debug instruction uses, and phi uses.
- Phi nodes conceptually live on EBB entry and carry one input per incoming edge unless simplified to a degenerate single-input form.
- Call clobbers can be represented either explicitly as `clobber_info` objects or implicitly through higher-level call-clobber notes elsewhere in the subsystem.

## Dependencies
- Depends directly on forward-declared RTL SSA entities such as `bb_info`, `ebb_info`, `insn_info`, and `phi_info`.
- Uses GCC utility types and conventions visible through the declarations: `pointer_mux`, `array_slice`, `list_iterator`, `default_splay_tree`, `default_rootless_splay_tree`, `pretty_printer`, `machine_mode`, and `rtx_obj_reference`.

## Integration Points
- Serves as the shared type layer for `blocks.*`, `functions.*`, `insns.*`, `changes.*`, `internals.*`, and `is-a.inl`.
- Its lookup wrappers (`def_lookup`, `use_lookup`) are the interface used by higher-level block construction and instruction-change code to reason about surrounding SSA state.
- Its dump/print declarations establish the debugging contract consumed across the RTL SSA subsystem.

## Risks
- Many invariants are encoded structurally rather than mechanically enforced by the type system, especially the overloaded prev/next pointers and partitioned use lists.
- Memory efficiency relies on pointer tagging, shared storage, and lazy tree creation; small invariant breaks can corrupt multiple traversal modes.
- Debug and nondebug uses intentionally behave differently, which is good for codegen isolation but increases the chance of subtle liveness corner cases.

## Test/Build Signals
- The file exposes numerous `dump` and `debug` hooks, which suggests heavy manual inspection support.
- `check_integrity` declarations and the extensive invariant comments indicate that checking builds are expected to validate this layer.
- Because nearly every other listed file depends on these types, normal RTL SSA construction and mutation paths implicitly exercise this interface.
