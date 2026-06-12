# Research: sources/gcc/gcc/cselib.cc

## Purpose
`cselib.cc` implements GCC's RTL common-subexpression-elimination value tracker. It maintains equivalence classes for registers, memory references, and derived RTL expressions while scanning instructions, so later passes can ask "what value does this RTL currently hold?" and invalidate that knowledge when stores, calls, labels, or frame-pointer setup make it stale.

## Important APIs/data structures
- `cselib_val`: canonical tracked value object with a hash, unique `uid`, `val_rtx` backpointer, current location list `locs`, address users `addr_list`, and memory-containing chain link.
- `elt_loc_list`: per-value list of concrete RTL locations and the `setting_insn` that established each equivalence.
- `elt_list`: shared list node used for register-mode mappings and memory-address reverse mappings.
- `cselib_hasher`: hash-table adapter for `cselib_hash_table` and `cselib_preserved_hash_table`, comparing candidate RTLs against existing values via `rtx_equal_for_cselib_1`.
- Global state: `reg_values`, `used_regs`, `first_containing_mem`, `callmem`, `next_uid`, useless-value counters, preserved-value tables, and allocator pools.
- Public entry points:
  - `cselib_init`, `cselib_finish`, `cselib_clear_table`, `cselib_reset_table`
  - `cselib_lookup`, `cselib_lookup_from_insn`
  - `cselib_process_insn`, `cselib_invalidate_rtx`
  - preservation helpers such as `cselib_preserve_value`, `cselib_add_permanent_equiv`, `cselib_record_sp_cfa_base_equiv`
  - query/debug helpers such as `cselib_have_permanent_equivalences`, `cselib_sp_derived_value_p`, `dump_cselib_table`
- Hooks:
  - `cselib_discard_hook` fires before useless preserved values are freed.
  - `cselib_record_sets_hook` observes decoded sets before invalidation/recording completes.

## Control flow
- Initialization in `cselib_init` configures whether memory and/or preserved constants are tracked, creates special `callmem` sentinels, sizes `reg_values`, allocates `used_regs`, and creates the main hash tables.
- Value lookup is centralized in `cselib_lookup_1`:
  - registers are resolved through `REG_VALUES(regno)` by mode;
  - memory is delegated to `cselib_lookup_mem`;
  - all other RTL is hashed with `cselib_hash_rtx`, interned in `cselib_hash_table`, then normalized through `cselib_subst_to_values`.
- `cselib_process_insn` is the main per-insn driver:
  - flushes everything at labels/setjmp when preservation is disabled;
  - handles call clobbers by invalidating call-clobbered registers and affected memory;
  - invokes `cselib_record_sets` to decode `SET`s and autoinc effects, look up source values, invalidate written destinations, and record new equivalences;
  - performs post-call `CLOBBER` invalidation and special stack/frame-pointer handling;
  - garbage-collects useless values when thresholds are exceeded.
- `cselib_record_sets` does a two-phase update:
  - collect writes from `SET`, `PARALLEL`, and implicit autoinc updates;
  - look up source values before invalidation;
  - invalidate destinations via `note_pattern_stores`;
  - record surviving equivalences via `cselib_record_set`.
- Invalidation is split by storage class:
  - `cselib_invalidate_regno` and `cselib_invalidate_regno_val` remove overlapping register mappings and strip matching register locs from canonical values;
  - `cselib_invalidate_mem` scans the containing-memory chain and drops MEM locs conservatively, with special-case logic for const/pure calls and stack-derived addresses.
- Finalization in `cselib_finish` releases pools, clears tables, drops preservation state, and resets counters.

## Dependencies
- RTL/back-end infrastructure: `rtl.h`, `emit-rtl.h`, `rtl-iter.h`, `regs.h`, `backend.h`, `target.h`, `tm_p.h`.
- Dataflow and alias logic: `df.h`, `alias.h`, `predict.h`, `function-abi.h`.
- GCC diagnostics/debug dumping: `dumpfile.h`.
- Shared value model from `cselib.h`.

## Integration points
- Used by RTL optimization and debug/var-tracking style passes that need stable value-numbering across instruction scans.
- `cselib_record_sets_hook` allows an external pass to inspect normalized sets before the library commits its updates.
- Preservation APIs support clients that need values to survive table resets or block boundaries, especially CFA/SP-related tracking.
- `dump_cselib_table` and `TDF_CSELIB` dumping integrate with GCC's dump infrastructure for debugging pass behavior.

## Risks
- State is heavily global and pass-scoped; misuse across nested or concurrent analyses would corrupt results.
- Correctness depends on conservative invalidation. Under-invalidation around calls, stack-derived memory, autoinc addressing, or debug-only locations would produce stale equivalences.
- The register table tracks multiple modes per reg with invariants about the head node; those invariants are subtle and easy to break during maintenance.
- Debug-location promotion changes behavior depending on whether the current insn is a debug insn, so changes here can create debug/non-debug divergence.
- Compile-time cost is explicitly managed with useless-value counters and prune lists; regressions in pruning can become quadratic on large RTL functions.

## Test/build signals
- There are no self-contained unit tests in this file.
- Assertions such as duplicate-slot checks, mode invariants, and type/size assumptions provide internal debug-build signals.
- `dump_file` support with `TDF_CSELIB` is the primary runtime observability mechanism for pass-level validation.
- Successful inclusion of generated GC support (`gt-cselib.h`) is also a build-time signal that GTY-managed structures remain consistent.
