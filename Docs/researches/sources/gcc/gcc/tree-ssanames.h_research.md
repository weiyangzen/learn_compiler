# Research: sources/gcc/gcc/tree-ssanames.h

## Purpose
This header declares the public representation and helper API for SSA names and their attached metadata. It covers pointer alias/alignment metadata, range metadata, SSA-name allocation/copy/release helpers, flow-sensitive info reset/save utilities, and convenience wrappers bound to `cfun`.

## Important APIs/Data Structures
- `struct ptr_info_def`: per-pointer SSA metadata containing `pt_solution pt`, known byte `align`, and `misalign`.
- Macros `SSANAMES(fun)`, `DEFAULT_DEFS(fun)`, `num_ssa_names`, `ssa_name(i)`, and `FOR_EACH_SSA_NAME(...)`.
- Range/bit APIs: `set_range_info`, `set_nonzero_bits`, `set_bitmask`, `get_nonzero_bits`, `get_known_nonzero_bits`, `ssa_name_has_boolean_range`.
- Lifecycle APIs: `init_ssanames`, `fini_ssanames`, `ssanames_print_statistics`, `make_ssa_name_fn`, `init_ssa_name_imm_use`, `release_ssa_name_fn`, `flush_ssaname_freelist`.
- Pointer-info APIs: `get_ptr_info_alignment`, `mark_ptr_info_alignment_unknown`, `set_ptr_info_alignment`, `adjust_ptr_info_misalignment`, `get_ptr_info`, `set_ptr_nonnull`.
- Copy/duplication APIs: `copy_ssa_name_fn`, `duplicate_ssa_name_fn`, `duplicate_ssa_name_ptr_info`, `duplicate_ssa_name_range_info`, `maybe_duplicate_ssa_info_at_copy`.
- Reset/release APIs: `reset_flow_sensitive_info`, `reset_flow_sensitive_info_in_bb`, `release_defs`, `replace_ssa_name_symbol`.
- Inline wrappers `make_ssa_name`, `copy_ssa_name`, `duplicate_ssa_name`, `release_ssa_name`, `make_temp_ssa_name`.
- `flow_sensitive_info_storage`: class interface for saving/restoring temporary range or pointer flow-sensitive state.

## Control Flow
The header itself contains only convenience wrappers and declarations, but it defines the usage pattern for callers: allocate names via `make_ssa_name*`, copy or duplicate them with metadata-aware helpers, reset flow-sensitive metadata when control flow invalidates it, and release names through the `cfun`-bound wrappers. `flow_sensitive_info_storage` formalizes a save / save-and-clear / restore lifecycle for passes that need to temporarily drop flow-sensitive facts.

## Dependencies
- Requires GCC tree/SSA/GIMPLE definitions and range classes such as `vrange_storage` and `wide_int`.
- The wrappers assume a valid current function `cfun`.
- Implementation is primarily in `tree-ssanames.cc`.

## Integration Points
This header is the interface used by most SSA-producing and SSA-transforming passes. Range propagation, pointer analysis, SSA update logic, and lowering passes all consume these declarations to preserve metadata consistently while creating or rewriting names.

## Risks
- The macro-heavy interface (`num_ssa_names`, `ssa_name(i)`) is convenient but easy to misuse if `cfun` or `gimple_df` is not initialized.
- `ptr_info_def` deliberately separates alignment from points-to/nullness semantics; callers that mutate fields directly instead of via helpers can violate invariants.
- The distinction between `copy_ssa_name` and `duplicate_ssa_name` matters: only the latter preserves attached metadata.

## Test/Build Signals
Successful compilation of SSA clients against this header is the basic build signal. Runtime confidence comes from correct SSA name allocation/release, preserved range and pointer metadata, and passes using `flow_sensitive_info_storage` without losing or corrupting attached facts.
