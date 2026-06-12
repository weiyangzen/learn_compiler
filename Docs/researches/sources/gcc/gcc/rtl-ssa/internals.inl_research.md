# Research: sources/gcc/gcc/rtl-ssa/internals.inl

## Purpose
- Implements the small but invariant-critical inline methods for RTL SSA’s core data structures.
- Encodes constructors, link-state updates, allocation helpers, mode-combination rules, and compact pointer-mux manipulations that the rest of the subsystem relies on pervasively.

## Important APIs/Data Structures
- Inline constructors for `access_info`, `use_info`, `def_info`, `clobber_info`, `set_info`, `phi_info`, `def_node`, `clobber_group`, `insn_info::order_node`, `insn_call_clobbers_note`, `insn_info`, `bb_info`, `ebb_call_clobbers_info`, and `ebb_info`.
- Link and state helpers such as `use_info::set_prev_use`, `set_next_use`, `clear_use_links`; `def_info::set_prev_def`, `set_next_def`, `set_splay_root`; and `insn_info::set_prev_sametype_insn`, `set_next_any_insn`, `clear_insn_links`.
- `function_info::build_info` inline methods for recording current register/memory defs.
- Allocation helpers `function_info::allocate` and `allocate_temp`, plus `append_insn`, `start_insn_accesses`, `combine_modes`, and `dump_using`.

## Control Flow
- The file does not drive a top-level algorithm, but it defines the low-level state transitions used by all higher-level control flow:
- constructors initialize compact defaults,
- link helpers switch overloaded pointer fields between “head/tail marker” and “prev/next element” roles,
- allocation helpers build permanent or temporary objects on the correct obstack,
- `append_insn` ensures the first instruction and nondebug tail are initialized consistently,
- `combine_modes` widens register modes conservatively, treating `BLKmode` as “unknown”.

## Dependencies
- Depends on every major RTL SSA type from the listed headers and on GCC placement-new, obstack, and pretty-printer infrastructure.
- Uses `static_assert` to tie the chosen obstack alignment to the actual alignment needs of the stored classes.

## Integration Points
- Included by multiple `.cc` files so that these primitives are available without separate linkage.
- Supplies the machinery that `blocks.cc`, `insns.cc`, `changes.cc`, and `functions.cc` assume for efficient persistent and temporary object handling.
- The `dump_using` helper underpins many of the subsystem’s `dump` implementations.

## Risks
- These methods sit directly on representation invariants; a one-line bug here would fan out into nearly every traversal and mutation path.
- The overloaded pointer fields are space-efficient but obscure, making maintenance harder than with explicit head/tail/node fields.
- The alignment and trivial-destruction assumptions around obstacks are strict; changing any stored type’s destructor or alignment requirement would need coordinated updates.

## Test/Build Signals
- Multiple helper methods explicitly mention assert checking, indicating that checking builds are expected to verify link-state sanity.
- Because these are inline methods included everywhere, compile-time and runtime coverage is naturally broad across the subsystem.
- `static_assert` guards provide immediate build-time feedback if representation assumptions drift.
