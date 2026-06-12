# Research: sources/gcc/gcc/explow.h

## Purpose
`explow.h` is the public declaration surface for low-level RTL expansion helpers implemented in `explow.cc`. It exposes the small, reusable primitives that other GCC components call to legalize addresses, force values into registers, manage stack adjustments and dynamic allocations, handle promotion rules, and query hard return-value locations.

## Important APIs/data structures
- Address and memory legalization:
  - `validize_mem`
  - `use_anchored_address`
  - `memory_address_addr_space`
  - `memory_address` macro for the generic address space
  - `eliminate_constant_term`
- Register helpers:
  - `copy_to_reg`
  - `copy_addr_to_reg`
  - `copy_to_mode_reg`
  - `copy_to_suggested_reg`
  - `force_reg`
  - `force_subreg`, `force_lowpart_subreg`, `force_highpart_subreg`
  - `force_not_mem`
- Promotion API:
  - `promote_function_mode`
  - `promote_mode`
  - `promote_decl_mode`
  - `promote_ssa_mode`
- Stack API:
  - `adjust_stack`, `anti_adjust_stack`
  - `anti_adjust_stack_and_probe`
  - `anti_adjust_stack_and_probe_stack_clash`
  - stack-clash loop helpers
  - `emit_stack_save`, `emit_stack_restore`
  - `update_nonlocal_goto_save_area`
  - `record_new_stack_level`
  - `allocate_dynamic_stack_space`
  - `get_dynamic_stack_size`
  - `get_dynamic_stack_base`
  - `align_dynamic_address`
  - `emit_stack_probe`
  - `probe_stack_range`
- Result-location API:
  - `hard_libcall_value`
  - `hard_function_value`
- `enum save_level` classifies save/restore semantics as `SAVE_BLOCK`, `SAVE_FUNCTION`, or `SAVE_NONLOCAL`.

## Control flow
- As a header, `explow.h` mostly defines contracts rather than behavior.
- The logical flow implied by the declarations is:
  - callers first legalize addresses or memory refs;
  - then force values or subregs into acceptable RTL forms;
  - then apply ABI or storage promotion queries if needed;
  - then manipulate the stack or allocate dynamic stack space using the exported helpers;
  - finally query hard return-value homes for calls/libcalls.
- The only inline behavior here is the `memory_address` macro, which standardizes callers on the generic address space wrapper.

## Dependencies
- The declarations assume GCC internal types such as `rtx`, `tree`, `machine_mode`, `poly_uint64`, `poly_int64`, `HOST_WIDE_INT`, and `addr_space_t` are already in scope.
- The stack APIs implicitly depend on target hooks and global compiler state from the implementation, even though that is not visible here.
- The header includes no implementation-specific state, so it is purely an API boundary.

## Integration points
- `except.cc` includes this header and uses its address/register helpers while building EH runtime structures.
- General expression expansion and backend preparation code use this header to share one legalization/probing/promotion toolkit instead of duplicating logic.
- The `enum save_level` contract is the shared vocabulary between generic callers and target-specific stack save/restore implementations.

## Risks
- Because the header is thin, most risk is contract misuse:
  - calling `force_reg` or `copy_to_mode_reg` with the wrong mode,
  - assuming `validize_mem` changes non-`MEM` operands,
  - using stack helpers without understanding when they update nonlocal-goto or SjLj state.
- The stack-clash and probing entry points are security-sensitive interfaces. Callers need to choose the right helper for their allocation model.
- The header exposes many low-level primitives with overlapping names; misuse is easy if a caller does not distinguish address values from memory values or storage-mode promotion from calling-convention promotion.

## Test/build signals
- The breadth of the exported API is itself a signal that this header sits on critical expansion paths; missing prototypes or signature drift would cause wide build failures.
- The split between generic helpers, probing helpers, and result-location helpers suggests tests should exercise multiple compiler modes and targets rather than a single host configuration.
- Since the implementation contains dump output and assertions for several of these APIs, consumers typically get failure signals through backend assertions, invalid RTL diagnostics, or option-specific codegen tests rather than through anything declared in the header itself.
