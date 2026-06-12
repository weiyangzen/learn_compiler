# Research: sources/gcc/gcc/config/xtensa/xtensa.cc

## Purpose
This is the main GCC backend implementation for Xtensa. It wires the target hook table, validates immediates and addresses, lowers calls/TLS/atomics, defines ABI and varargs behavior, manages frames and trampolines, computes costs, performs Xtensa-specific reorg and hardware-loop optimization, and implements two custom passes for large-constant legalization and synthesis.

## Important APIs/data structures
- Core backend state:
  - `struct machine_function`: per-function frame, varargs, and postreload state.
  - `xtensa_hard_regno_mode_ok_p`: cached register/mode compatibility table.
  - `enum internal_test`: normalized relational-test index set.
- Hooked subsystems:
  - Addressing/TLS: `xtensa_legitimate_address_p`, `xtensa_legitimize_address`, `xtensa_legitimize_tls_address`, `xtensa_output_addr_const_extra`.
  - ABI/calls: `xtensa_function_arg*`, `xtensa_function_value`, `xtensa_expand_call`, `xtensa_emit_call`, `xtensa_emit_sibcall`, `xtensa_static_chain`.
  - Varargs/builtins: `xtensa_build_builtin_va_list`, `xtensa_builtin_saveregs`, `xtensa_va_start`, `xtensa_gimplify_va_arg_expr`, `xtensa_init_builtins`.
  - Frames/prologue: `compute_frame_size`, `xtensa_frame_pointer_required`, `xtensa_initial_elimination_offset`, `xtensa_expand_prologue`, `xtensa_expand_epilogue`.
  - Atomics/loops: `xtensa_expand_compare_and_swap`, `xtensa_expand_atomic`, `xtensa_emit_loop_end`, `xtensa_reorg`, `xtensa_can_use_doloop_p`.
  - Costs and literals: `xtensa_register_move_cost`, `xtensa_rtx_costs`, `xtensa_insn_cost`, `xtensa_output_literal`.
  - Custom passes: `pass_xtensa_largeconst1` and `pass_xtensa_largeconst2`.
- Integration object:
  - `struct gcc_target targetm = TARGET_INITIALIZER` plus dozens of `#define TARGET_*` hook bindings.

## Control flow
The file starts by binding a large target hook surface to Xtensa-specific implementations. Option override initializes ABI defaults, strict-alignment policy, PIC legality, register/mode tables, and disables hot/cold partitioning and late-combine by default. During expansion and reload, the backend validates addressing, rewrites TLS references according to model, emits calls and branch/movcc assembly forms, handles subword atomics via aligned SI compare-and-swap loops, and computes frame layout including call-saved registers and static-chain handling. Varargs lowering builds a custom `va_list` record, saves incoming argument registers, and emits tree-level gimplification for `va_arg`. Reorg recomputes CFG/DF state and transforms eligible innermost loops into hardware zero-overhead loops. The late large-constant machinery runs in two passes: `largeconst1` restores legitimate literal-pool forms after postreload when needed, while `largeconst2` converts eligible constant loads into cheaper synthesized instruction sequences selected by cost.

## Dependencies
This backend depends on nearly every major GCC backend subsystem: RTL emission, recog, DF, CFG, tree lowering, builtins, optabs, hardware loop support, pass management, and target configuration macros from Xtensa headers. It also consults dynamic configuration data exposed by `xtensa-dynconfig.cc` through generated `XCHAL_*` properties and related config accessors.

## Integration points
`xtensa.cc` is the execution core behind `xtensa-protos.h`, `xtensa-passes.def`, and OS-specific headers like `elf.h`, `linux.h`, and `uclinux.h`. The file’s hook implementations are invoked across GCC phases from option parsing to final assembly emission. Its pass factories are inserted by `xtensa-passes.def`, and its `xtensa_multibss_section_type_flags` helper is exported to `elf.h`.

## Risks
This file concentrates many ABI-sensitive behaviors: argument passing, frame layout, TLS model lowering, trampoline format, and atomic emulation must all match the real Xtensa ABI and assembler capabilities. The large-constant strategy is particularly subtle because it temporarily permits non-legitimate constant forms, then repairs them later depending on `CONST16`, literal-pool, and optimization state. Hardware-loop rewrites, PIC/TLS interactions, and cost-model assumptions are additional areas where regressions can be target-specific and hard to detect without focused tests.

## Test/build signals
Meaningful signals include ABI tests for calling conventions and varargs, execution tests for TLS and atomics, loop-generation tests for zero-overhead loops, and assembly scans for constant materialization under different `CONST16`/literal-pool modes. Pass dumps are useful for validating `xt_largeconst1` and `xt_largeconst2`, while compile-only coverage across Linux, uClinux, and ELF simulator configurations helps catch hook/API drift.
