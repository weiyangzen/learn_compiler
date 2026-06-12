# Research: sources/gcc/gcc/rtl-ssa/access-utils.h

## Purpose
`rtl-ssa/access-utils.h` provides inline algorithms and query helpers for working with RTL SSA access objects. It is the convenience layer over the underlying SSA data model: resource tests, array filtering, def/use navigation, clobber-group navigation, sorted-array operations, and access-search routines that higher-level passes can compose cheaply.

## Important APIs/Data Structures
- Resource-level helpers:
  - `full_register`
  - `accesses_include_hard_registers`
  - `accesses_include_nonfixed_hard_registers`
  - `accesses_include_memory`
  - `memory_access`
  - `drop_memory_access`
- Array manipulation helpers:
  - `filter_accesses`
  - `remove_regno_access`
  - `check_remove_regno_access`
  - `find_access`
  - `find_access_index`
  - `sort_accesses`
  - `merge_access_arrays`
  - `insert_access`
  - `remove_note_accesses`
  - `remove_uses_of_def`
- Def/use shape helpers:
  - `set_with_nondebug_insn_uses`
  - `access_insn`
  - `access_value`
  - `look_through_degenerate_phi`
  - `single_set_info`
- Clobber-group and definition helpers:
  - `first_clobber_in_group`
  - `last_clobber_in_group`
  - `clobber_group_or_single_def`
  - `first_def`
  - `last_def`
- Search/navigation helpers over splay-tree-backed structures:
  - `lookup_use`, `lookup_def`, `lookup_clobber`, `lookup_call_clobbers`
  - `prev_call_clobbers`, `next_call_clobbers`
  - `first_nondebug_insn_use`, `last_nondebug_insn_use`
  - `last_access`, `prev_access`, `first_access`, `next_access`
- Conflict predicates:
  - `accesses_reference_same_resource`
  - `insn_clobbers_resources`

## Control Flow
The header is organized as a stack of increasingly higher-level operations.

At the bottom are trivial predicates on sorted access arrays: memory is conventionally the final element, hard registers sort first, and all arrays are expected to be unique by `regno`. Those assumptions power binary-search helpers like `find_access` and `find_access_index`.

The next layer transforms arrays using `obstack_watermark`-scoped allocation. `filter_accesses`, `remove_regno_access`, and the merge/insert wrappers all preserve the sorted-access invariant and return typed views (`access_array`, `def_array`, or `use_array`) over newly allocated storage.

Above that are def/use navigation helpers. The file encodes the semantics of RTL SSA links:
- a use's "value" is its defining `set_info`
- a set's "value" is itself
- clobbers do not produce values
- degenerate phi nodes can often be transparently looked through

The search routines then walk definition chains and use chains while respecting ignore predicates supplied by the caller. This lets optimization code ask questions like "what is the previous relevant access to this resource, ignoring note-only or temporary effects?" without open-coding the details of debug uses, grouped clobbers, or nondebug-use subsequences.

## Dependencies
- Lives inside `namespace rtl_ssa` and depends on types declared by the broader RTL SSA subsystem, particularly `access_info`, `use_info`, `set_info`, `phi_info`, `clobber_info`, `def_info`, `def_mux`, `def_node`, `insn_info`, `access_array`, `use_array`, `def_array`, and various splay-tree aliases.
- Uses GCC target/global register state (`regno_reg_rtx`, `fixed_regs`, `HARD_REGISTER_NUM_P`).
- Depends on `obstack_watermark` allocation conventions from the RTL SSA infrastructure.
- Some functions are thin wrappers over non-template implementations in `accesses.cc`.

## Integration Points
- This header is a core utility layer used by RTL SSA analyses and transformations that need to interrogate or rewrite access sets.
- The ignore-predicate template design lets movement/change code supply domain-specific filters without duplicating traversal logic.
- The typed wrappers around `merge_access_arrays_base`, `insert_access_base`, and `remove_note_accesses_base` connect header-only convenience code to the concrete implementation in `accesses.cc`.
- The clobber-group helpers align consumers with the grouped-clobber invariants maintained by `function_info`.

## Risks
- Many helpers assume access arrays are sorted by unique `regno`; violating that precondition can silently break binary search or merge behavior.
- The interface is efficient because it exposes raw subsystem concepts directly, but that also means callers must understand debug-use ordering, degenerate phis, grouped clobbers, and obstack lifetimes.
- Template-based ignore predicates are flexible but can hide subtle semantic choices; different callers may get different answers to "previous access" depending on what they ignore.
- The memory-access convention of "memory is last if present" is simple but global; violating it elsewhere would ripple through this header.

## Test/Build Signals
- Numerous `gcc_assert`/`gcc_checking_assert` checks protect core invariants like successful removals and sorted uniqueness assumptions.
- Heavy use of `inline` and templates means correctness is exercised by consumers at compile time and runtime rather than through a separate object file.
- The presence of non-template base-function declarations signals the division of labor with `accesses.cc`.
