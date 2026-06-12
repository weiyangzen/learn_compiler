# Research: sources/gcc/gcc/cselib.h

## Purpose
`cselib.h` declares the RTL common-subexpression-elimination library interface and the value objects that clients manipulate. It exposes the lifecycle, lookup, invalidation, preservation, and debug APIs implemented in `cselib.cc`.

## Important APIs/data structures
- `struct cselib_val`: core value-number record with:
  - packed `hash`, `in_preserved_table_p`, and `all_locs_preserved_p` flags;
  - integer `uid`;
  - `val_rtx` VALUE node pointing back to the struct;
  - linked lists of equivalent locations (`locs`) and memory-address users (`addr_list`);
  - `next_containing_mem` link for the global containing-memory chain.
- `struct elt_loc_list`: `(loc, setting_insn)` pairs for all RTLs currently known to hold the same value.
- `struct cselib_set`: normalized representation of one instruction effect, pairing `src`, `dest`, source value, and destination-address value.
- `enum cselib_record_what`:
  - `CSELIB_RECORD_MEMORY`
  - `CSELIB_PRESERVE_CONSTANTS`
- Callback contracts:
  - `cselib_discard_hook`
  - `cselib_record_sets_hook`
  - `cselib_expand_callback`
- Public functions cover:
  - lookup/substitution: `cselib_lookup`, `cselib_lookup_from_insn`, `cselib_subst_to_values`, `cselib_expand_value_rtx*`
  - lifecycle: `cselib_init`, `cselib_clear_table`, `cselib_finish`, `cselib_reset_table`
  - mutation: `cselib_process_insn`, `cselib_invalidate_rtx`
  - comparison/query: `rtx_equal_for_cselib_1`, `cselib_redundant_set_p`, `references_value_p`
  - preservation/SP/CFA helpers: `cselib_preserve_value`, `cselib_preserved_value_p`, `cselib_preserve_only_values`, `cselib_preserve_cfa_base_value`, `cselib_add_permanent_equiv`, `cselib_set_value_sp_based`, `cselib_sp_based_value_p`, `cselib_record_sp_cfa_base_equiv`, `cselib_sp_derived_value_p`
  - debugging: `dump_cselib_table`
- Inline helpers:
  - `canonical_cselib_val` follows VALUE-to-VALUE equivalence chains to the lowest-UID canonical value.
  - `rtx_equal_for_cselib_p` is a convenience wrapper around `rtx_equal_for_cselib_1`.

## Control flow
- This header does not implement pass logic itself, but it defines the client-visible sequence:
  - initialize with `cselib_init`;
  - query/update state with `cselib_lookup`, `cselib_process_insn`, and invalidation helpers while scanning RTL;
  - optionally preserve or annotate values via the preservation/SP APIs;
  - tear down with `cselib_finish`.
- `canonical_cselib_val` encodes an important invariant: a value may be represented by a VALUE location that points to an earlier canonical value, and clients should normalize before relying on identity.

## Dependencies
- Relies on GCC RTL core types such as `rtx`, `rtx_insn`, `machine_mode`, `bitmap`, and `HOST_WIDE_INT`.
- Assumes macros and helpers like `GET_CODE`, `VALUE`, `CSELIB_VAL_PTR`, and `gcc_checking_assert` are available from surrounding GCC headers.

## Integration points
- Included by passes that need RTL value numbering, redundancy checks, or debug-value expansion.
- The callback types allow external pass logic to hook discard events and inspect decoded instruction sets.
- The SP/CFA APIs are tailored for var-tracking and frame-analysis integration rather than generic CSE alone.

## Risks
- The exposed structs are not opaque, so clients can accidentally depend on internal invariants such as canonical VALUE chains or preserved-location flags.
- Many APIs require the caller to supply consistent `machine_mode` and enclosing MEM mode information; incorrect modes can poison lookups.
- The preservation and stack-derived helpers are specialized and easy to misuse if a client assumes they are general-purpose equivalence annotations.

## Test/build signals
- The inline helpers contain checking assertions that fire in checking builds when invariants are violated.
- Build success depends on this header staying synchronized with `cselib.cc` definitions and GCC RTL type/macros.
- The absence of implementation here means functional validation comes from the passes that include it and from RTL dump/debug behavior.
