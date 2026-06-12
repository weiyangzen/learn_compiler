# Research: sources/gcc/gcc/config/m68k/m68k-protos.h

## Purpose
Declares the exported M68K backend helper functions and scheduler/query entry points used by machine descriptions, constraints, macros, and generic GCC code.

## Important APIs/Data Structures
- RTL/output helpers under `#ifdef RTX_CODE`:
  - move emitters like `output_move_simode`, `output_move_double`
  - compare/branch helpers like `m68k_output_compare_*`, `m68k_output_branch_*`, `output_dbcc_and_branch`
  - call and bit-test helpers like `output_call`, `output_sibcall`, `output_btst`
  - PIC/TLS/legalization helpers like `legitimize_pic_address`, `m68k_legitimize_tls_address`, `m68k_tls_reference_p`
  - reload/prologue/epilogue support like `m68k_get_function_kind`, `m68k_initial_elimination_offset`, `m68k_epilogue_uses`, `m68k_final_prescan_insn`
- Target-macro support functions:
  - `print_operand_address`, `print_operand`, `notice_update_cc`
  - `m68k_legitimate_base_reg_p`, `m68k_legitimate_index_reg_p`, `m68k_legitimate_constant_p`
  - `m68k_libcall_value`, `m68k_function_value`
  - `m68k_output_movem`, `m68k_movem_pattern_p`
- Scheduler attribute APIs under `#ifdef HAVE_ATTR_cpu`:
  - `m68k_sched_cpu`, `m68k_sched_mac`
  - `m68k_sched_attr_opx_type`, `m68k_sched_attr_opy_type`, `m68k_sched_attr_size`, `m68k_sched_attr_op_mem`
- Non-RTX declarations:
  - `m68k_secondary_reload_class`, `m68k_preferred_reload_class`
  - `m68k_expand_prologue`, `m68k_expand_epilogue`, `m68k_use_return_insn`
  - `m68k_cpp_cpu_ident`, `m68k_cpp_cpu_family`, `init_68881_table`
  - `m68k_legitimize_call_address`, `m68k_legitimize_sibcall_address`
  - `m68k_hard_regno_rename_ok`, `m68k_push_rounding`

## Control Flow
The header itself has no control flow. It defines the callable interface surface that connects M68K machine descriptions and generic GCC target hooks to backend implementations, primarily in `m68k.cc` and legacy helper sources.

## Dependencies
- Depends on GCC types such as `rtx`, `rtx_insn`, `tree`, `machine_mode`, `HOST_WIDE_INT`, `poly_int64`, and scheduler attribute enums.
- Conditional sections rely on inclusion contexts that define `RTX_CODE` or generated attributes like `HAVE_ATTR_cpu`.

## Integration Points
- Included by `.md`-generated code, target headers, and backend sources that need M68K helper declarations.
- Serves as the contract for Linux target macros in `linux.h`, which call `m68k_function_value`, `m68k_libcall_value`, and sync/libfunc helpers elsewhere.
- Exposes both correctness hooks and tuning/scheduler hooks.

## Risks
- High surface-area prototype headers are vulnerable to signature drift, especially across conditionally compiled declarations.
- Mixed origins are visible in comments (`aux-output.c`, `m68k.cc`, `constraints.md`, `genattrtab`), so ownership is spread out and refactors can easily miss one integration path.

## Test/Build Signals
- Primary signals are compile-time: successful declaration matching across backend sources and generated machine-description code.
- Runtime/behavioral validation comes from tests covering moves, compares, PIC/TLS addressing, prologue/epilogue generation, and scheduling attributes.
