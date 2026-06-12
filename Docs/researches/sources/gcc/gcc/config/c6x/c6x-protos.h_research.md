# Research: sources/gcc/gcc/config/c6x/c6x-protos.h

## Purpose
This header declares the exported implementation surface of the TI C6x backend. It covers calling convention setup, addressing checks, move/call expansion, prologue/epilogue support, optimization hooks, unwind emission, and file-finalization hooks.

## Important APIs/Data Structures
- Calling convention and addressing declarations include `c6x_init_cumulative_args`, `c6x_block_reg_pad_upward`, `c6x_legitimate_address_p_1`, and `c6x_mem_operand`.
- Expansion helpers include `expand_move`, `c6x_expand_call`, `c6x_expand_compare`, `c6x_expand_cpymem`, `c6x_subword`, and `split_di`.
- Prologue/epilogue and frame helpers include `c6x_nsaved_regs`, `c6x_initial_elimination_offset`, `c6x_expand_prologue`, `c6x_expand_epilogue`, `c6x_return_addr_rtx`, and `c6x_set_return_address`.
- Scheduling/final-emission hooks include `c6x_get_unit_specifier`, `c6x_final_prescan_insn`, `c6x_output_file_unwind`, and `c6x_function_end`.
- Option hooks include `c6x_override_options` and `c6x_optimization_options`.
- `enum reg_class c6x_regno_reg_class (int);` exposes register-class classification.

## Control Flow
- There is no implementation here. The header allows generic GCC target macros, machine-description helpers, and other C6x source files to call into `c6x.cc`.
- The `#ifdef RTX_CODE` guard limits certain RTL-specific declarations to contexts where RTL enums/types are available.

## Dependencies
- Depends on GCC core types such as `CUMULATIVE_ARGS`, `rtx`, `machine_mode`, `HOST_WIDE_INT`, `rtx_insn`, `const_tree`, and `enum reg_class`.
- Coupled directly to out-of-line definitions in `c6x.cc`.

## Integration Points
- This is the declarative boundary for the C6x backend’s implementation file.
- Machine-description patterns and target hooks rely on these declarations to invoke target-specific logic from generic GCC paths.

## Risks
- Prototype mismatches against `c6x.cc` would either fail the build or cause subtle linkage/type issues.
- The `RTX_CODE` guard means include-context mistakes can hide declarations unexpectedly.

## Test/Build Signals
- Full C6x backend compilation is the main signal that the declarations remain synchronized with implementation.
- Any changes here should be followed by targeted codegen tests for calls, addressing modes, prologue/epilogue emission, and optimization hook behavior.
