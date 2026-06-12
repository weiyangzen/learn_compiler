# Research: sources/gcc/gcc/config/avr/avr-protos.h

## Purpose
This header is the AVR backend's public prototype surface for target-specific code used across GCC. It centralizes declarations for argument passing, register classes, expanders, asm output, RTL printers, load/store helpers, pass factories, logging, and target-global state. In practice, it is the glue header that lets the AVR backend's implementation files call each other without circular knowledge of definitions.

## Important APIs/Data Structures
- Front-end/target hooks:
  - `avr_function_arg_regno_p`, `avr_cpu_cpp_builtins`, `avr_regno_reg_class`, `avr_adjust_reg_alloc_order`, `avr_initial_elimination_offset`, `avr_simple_epilogue`, `avr_hard_regno_rename_ok`, `avr_return_addr_rtx`, `avr_register_target_pragmas`, `avr_init_expanders`.
- Tree-level declarations under `#ifdef TREE_CODE`:
  - BSS/common emission, function naming, external-symbol output, `avr_progmem_p`, and `avr_addr_space_supported_p`.
  - `avr_init_cumulative_args` becomes visible only when both tree and RTX interfaces are available.
- RTL/code-generation API under `#ifdef RTX_CODE`:
  - Chunking helpers such as `avr_chunk`, `avr_byte`, and `avr_word`.
  - Assembly output helpers like `output_movqi`, `avr_out_compare`, `avr_out_plus`, `avr_out_cpymem`, and the shift printers.
  - Expansion/splitting helpers such as `avr_emit_cpymemhi`, `avr_emit_xior_with_shift`, `avr_fix_inputs`, `avr_emit3_fix_outputs`, `avr_add_ccclobber`, `avr_split_shift`, `avr_split_shift_p`, `avr_split_ldst`, and `avr_split_fake_addressing_move`.
  - Address-space and library-call predicates, for example `avr_mem_flash_p`, `avr_load_libgcc_p`, `avr_xload_libgcc_p`, and `avr_load_libgcc_insn_p`.
  - Late-analysis helpers such as `reg_unused_after`, `avr_jump_mode`, `jump_over_one_insn_p`, and `avr_nonzero_bits_lsr_operands_p`.
- Inline utility:
  - `regmask(machine_mode mode, unsigned regno)` computes a bitmask covering the hard registers occupied by a value in a given mode.
- Pass factory declarations from `avr-passes.cc`:
  - `make_avr_pass_fuse_add`, `make_avr_pass_fuse_move`, `make_avr_pass_pre_proep`, `make_avr_pass_recompute_notes`, `make_avr_pass_casesi`, `make_avr_pass_ifelse`, `make_avr_pass_split_nzb`, `make_avr_pass_split_after_peephole2`, `make_avr_pass_2moves`.
- Logging interface:
  - Macros `avr_dump`, `avr_edump`, `avr_fdump`.
  - Function `avr_vdump`.
  - Bitfield struct `avr_log_t`, which toggles logging domains such as `address_cost`, `constraints`, `progmem`, and `rtx_costs`.
- Target-global state declarations:
  - Register RTX globals like `lpm_reg_rtx`, `tmp_reg_rtx`, `zero_reg_rtx`, `all_regs_rtx`, and condition-code registers.
  - Flags such as `n_avr_fuse_add_executed` and `avr_have_dimode`.

## Control Flow
- The header itself has no runtime control flow, but its preprocessor structure is important:
  - Basic target hooks are always declared.
  - Tree-specific APIs appear only when `TREE_CODE` is visible.
  - RTL-specific APIs, globals, and pass hooks appear only when `RTX_CODE` is available.
  - Floating-point output is gated by `REAL_VALUE_TYPE`.
- This selective exposure reflects GCC's layered compilation model. Files that participate only in front-end/tree work do not need the full RTL surface, while backend emission and split logic do.
- The logging macros route through `avr_vdump` and optionally `dump_file`, giving most AVR implementation code a consistent path for structured diagnostics.

## Dependencies
- The header depends heavily on GCC internal types: `tree`, `rtx`, `rtx_insn`, `machine_mode`, `addr_space_t`, `CUMULATIVE_ARGS`, `rtl_opt_pass`, and `REAL_VALUE_TYPE`.
- It assumes inclusion from GCC internals where macros like `TREE_CODE`, `RTX_CODE`, and `GCC_DUMPFILE_H` indicate which layers are available.
- Many declarations are backed by implementation files outside this header, especially `avr.cc`, `avr-log.cc`, and `avr-passes.cc`.
- The inline `regmask` depends on `GET_MODE_SIZE` and `as_a<fixed_size_mode>`, so the includer must already have appropriate mode machinery available.

## Integration Points
- This file is the primary declaration boundary across the AVR backend. Any source file implementing or consuming AVR target hooks is likely to include it indirectly through `tm_p.h`.
- The `make_avr_pass_*` declarations are the bridge between pass registration (`avr-passes.def`) and pass implementation (`avr-passes.cc`).
- Machine-description code uses declarations like `avr_split_shift`, `avr_casei_sequence_check_operands`, and `avr_split_fake_addressing_move` as helper hooks for patterns and splitters.
- Logging macros and `avr_log_t` integrate all AVR implementation files with a uniform debug/tracing interface.
- Global RTX declarations expose canonical hard-register objects that multiple implementation files must share consistently.

## Risks
- This header is broad. Adding, removing, or changing prototypes here can ripple across many backend translation units.
- Conditional declarations increase maintenance risk: a prototype may compile in one include context and disappear in another, so refactors must respect GCC's tree/RTL layering.
- Many declared functions encode backend invariants only by convention. Mismatched signatures between this header and implementation files would surface as compile errors, but semantic mismatches would be subtler.
- Global variable declarations like `all_regs_rtx` and `n_avr_fuse_add_executed` make ordering and initialization correctness important across the backend.
- The logging macros depend on `dump_file` availability and variadic formatting discipline; misuse would show up only at compile time or in malformed debug output.

## Test/Build Signals
- The main build signal is compile-time type checking across the AVR backend. This file is where missing declarations, signature drift, or incorrect conditional visibility become obvious.
- The presence of explicit pass factory declarations and logging macros indicates that the backend expects deep integration with GCC's pass manager and dump infrastructure.
- No tests execute from the header itself. Validation comes from successful AVR backend compilation, linkage of all declared symbols, and downstream passes being able to call the exported helpers without unresolved references.
- The grouping by `TREE_CODE`, `RTX_CODE`, and `REAL_VALUE_TYPE` is a structural signal of intended include contexts; build failures in those contexts are the most immediate regression detector.
