# Research: sources/gcc/gcc/config/s390/s390-protos.h

## Purpose

This header is the central declaration surface for the S/390 target backend and frontend glue. It exposes constraint helpers, option handlers, code-generation entry points, RTL expansion helpers, assembly printers, frontend builtin hooks, and pass-construction functions so the rest of the S/390 target can call across translation-unit boundaries without circular includes.

## Important APIs/Data Structures

The file does not define implementations, but its prototype groups reveal the target's major subsystems.

Constraint and option handling:

- `s390_mem_constraint`, `s390_O_constraint_str`, `s390_N_constraint_str`, `s390_float_const_zero_p`, `s390_check_symref_alignment`
- `s390_handle_option`

Core target frame and ABI hooks from `s390.cc`:

- `s390_initial_elimination_offset`, `s390_emit_prologue`, `s390_emit_epilogue`
- `s390_expand_split_stack_prologue`, `s390_output_split_stack_data`
- return/profiler hooks such as `s390_can_use_simple_return_insn`, `s390_function_profiler`, and `s390_return_addr_from_memory`

RTL-only declarations inside `#ifdef RTX_CODE`:

- compare/branch helpers like `s390_match_ccmode`, `s390_tm_ccmode`, `s390_select_ccmode`, `s390_emit_compare`, `s390_emit_jump`, and `s390_reverse_condition`
- address and PIC helpers such as `legitimate_la_operand_p`, `legitimize_pic_address`, `legitimize_reload_address`, and `s390_rel_address_ok_p`
- memory/string expansion helpers like `s390_expand_cpymem`, `s390_expand_movmem`, `s390_expand_setmem`, `s390_expand_cmpmem`, `s390_expand_vec_strlen`, and `s390_expand_vec_movstr`
- arithmetic/vector expansion helpers such as `s390_expand_addcc`, `s390_expand_vcond`, `s390_expand_vec_compare`, `s390_expand_vec_init`, `s390_expand_merge`, and the spaceship comparison helpers
- assembly output helpers like `print_operand`, `print_operand_address`, `s390_output_pool_entry`, and `s390_asm_output_function_label`
- indirect-branch hardening support through `enum s390_indirect_branch_type` and the thunk emission helpers

Frontend-facing declarations:

- `s390_cpu_cpp_builtins`
- `s390_register_target_pragmas`
- `s390_const_operand_ok`

Pass management:

- `make_pass_s390_early_mach`

The header also contains one small local type definition:

- `enum s390_indirect_branch_type` with `jump`, `call`, and `return` variants, used by the thunk emission interfaces.

## Control Flow

The header itself has no runtime control flow, but it deliberately partitions declarations by inclusion context:

1. Always-available declarations cover generic target hooks and non-RTL helpers.
2. `#if S390_USE_TARGET_ATTRIBUTE` exposes target-attribute helpers only when that feature is compiled in.
3. `#ifdef RTX_CODE` gates the large RTL-only surface so frontend code can include the header without dragging in RTL definitions.
4. The footer exposes frontend builtin registration and pass-construction hooks to the broader target infrastructure.

That conditional structure is an important design choice: the file acts as a boundary between frontend-safe and backend-only APIs.

## Dependencies

- The declarations depend on many GCC core types being visible beforehand, including `tree`, `rtx`, `rtx_insn`, `machine_mode`, `reg_class`, `gcc_options`, `cl_decoded_option`, `location_t`, and `FILE`.
- The `RTX_CODE` guard assumes consumers define that macro only in contexts where RTL types are valid.
- `S390_USE_TARGET_ATTRIBUTE` controls whether target-attribute support APIs exist.
- The comments tie several prototypes to specific implementation files such as `s390-common.cc`, `s390.cc`, and `s390-c.cc`.

## Integration Points

- Machine descriptions and constraint code rely on the constraint and RTL helper declarations.
- frontend code includes this header for `s390_cpu_cpp_builtins`, `s390_register_target_pragmas`, and `s390_const_operand_ok`.
- option parsing uses `s390_handle_option`.
- pass registration uses `make_pass_s390_early_mach`.
- indirect-branch mitigation logic shares `enum s390_indirect_branch_type` across callers and thunk emitters.

This header is effectively the target-wide API catalog for S/390.

## Risks

- The breadth of the header makes it a synchronization hotspot. Prototype drift causes compile errors at best and calling-convention mismatches at worst.
- The frontend/backend split is easy to violate accidentally; adding an RTL-dependent declaration outside `#ifdef RTX_CODE` would break frontend compilation.
- Conditional declarations under `S390_USE_TARGET_ATTRIBUTE` must match conditional definitions elsewhere or the target build can vary by configuration.
- The comment labels identify expected implementation homes, but they are descriptive rather than enforced. Moving implementations without updating these groupings can mislead maintainers.

## Test/Build Signals

- Compile-time signature checking is the strongest immediate signal because so many translation units include this header.
- Frontend-only builds are a useful signal for the `RTX_CODE` partitioning; if frontend inclusion starts needing RTL types, this header arrangement has regressed.
- Link-time unresolved symbol failures would indicate declaration/definition drift across the target implementation.
- Behavioral tests for address legitimacy, compare mode selection, vector lowering, indirect branch thunks, and target pragmas all indirectly validate the API surface declared here.
