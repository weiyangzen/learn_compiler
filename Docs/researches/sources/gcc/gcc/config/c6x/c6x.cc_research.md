# Research: sources/gcc/gcc/config/c6x/c6x.cc

## Purpose
This file is the main GCC backend implementation for TI C6X. It supplies the target hook bodies that turn the macro contract from `c6x.h` into executable compiler behavior: ABI selection, register policy, calling convention, section placement, scheduling, machine-dependent reorganization, unwind emission, and intrinsic builtin lowering.

## Important APIs/Data Structures
`c6x_arch_table` maps `-march` strings to CPU variants and feature masks loaded from `c6x-isas.def`. `c6x_sched_insn_info` and the `insn_info` vector record scheduled clock, packet reservation, predicate rewrite state, and unit masks per insn UID. `machine_function` carries per-function backend state such as `contains_sibcall`. `c6x_sched_context` is the core scheduling state object, tracking issue clock, jumps in flight, DFA snapshots, register access counts, and cross-path hazards. The file also defines builtin metadata through `enum c6x_builtins`, `c6x_builtin_decls`, and `builtin_description`.

Key exported or hook-facing entry points include `c6x_option_override`, `c6x_conditional_register_usage`, `c6x_init_libfuncs`, `c6x_file_start`, `c6x_function_arg`, `c6x_function_value`, `c6x_legitimate_address_p`, `c6x_sched_*`, `c6x_reorg`, `c6x_rtx_costs`, `c6x_init_builtins`, and `c6x_expand_builtin`.

## Control Flow
Initialization starts in `c6x_option_override`, which resolves `-march`, disables generic second scheduling and modulo scheduling in favor of backend-managed versions, initializes DFA unit codes, and enforces the DSBT and PIC relationship. `c6x_file_start` later emits ABI attributes and controls when variable tracking is deferred.

Argument passing flows through `c6x_init_cumulative_args`, `c6x_function_arg`, and `c6x_function_arg_advance`, with special handling for big-endian aggregates and oversized by-reference objects. Return-value placement uses `c6x_function_value`, `c6x_libcall_value`, `c6x_struct_value_rtx`, and `c6x_return_in_memory`.

The late backend pipeline is centered on `c6x_reorg`. When scheduling-after-reload is enabled, it splits delayed operations, schedules EBBs or selective scheduling, conditionally predicates late-issued insns, rewrites calls, assigns packet reservations, optionally runs variable tracking, emits explicit NOPs for timing gaps, and finally bundles parallel issue packets into `SEQUENCE` RTXes. The scheduler hooks share state through `c6x_sched_context`, using `c6x_sched_reorder`, `c6x_variable_issue`, `c6x_adjust_cost`, and related helpers to model jump delay slots, register access limits, cross-path stalls, and unit reservations.

Builtin handling is separate but straightforward: `c6x_init_builtins` registers machine builtins, while `c6x_expand_builtin` maps them onto machine descriptions and emits RTL.

## Dependencies
This file depends heavily on GCC backend internals such as RTL, optabs, DFA scheduling, EH/unwind machinery, var tracking, hw-doloop support, and builtin registration APIs. It consumes generated machine description attributes from files like `c6x-sched.md` and `c6x-mult.md`, CPU tables from `c6x-isas.def`, and macro contracts from `c6x.h`. It also relies on ELF and DSBT configuration from the adjacent target headers.

## Integration Points
The bottom of the file binds its implementations into GCC through many `TARGET_*` hook definitions. It integrates with `c6x_intrinsics.h` by defining the `__builtin_c6x_*` operations that the public header wraps. Section naming and small-data behavior align with `elf-common.h`, `elf.h`, and `uclinux-elf.h`. The call/trampoline/cache-flush path connects directly to the `CLEAR_INSN_CACHE` macro on uClinux targets.

## Risks
The highest-risk area is the custom scheduling and reorg pipeline. It combines split real/shadow insns, predicate rewriting, call rewriting, jump-delay modeling, packet bundling, and manual NOP insertion, so small changes can silently break timing or correctness. ABI-sensitive code for big-endian aggregate passing and returns is another fragile area. DSBT and PIC handling is also tightly constrained; the file force-enables PIC for DSBT and rejects unsupported combinations. Builtin lowering is relatively small but coupled to exact machine-description operand modes and predicates.

## Test/Build Signals
Build wiring comes from the `tic6x` target selection in `config.gcc` and generated machine-description inputs listed by `config/c6x/t-c6x`. The builtin path is visibly exercised by `gcc.target/tic6x/builtins/*` tests that include `c6x_intrinsics.h`. This file has no local self-test harness; regressions are most likely to surface as target codegen changes, scheduling differences, or assembler/linker failures during `tic6x` target builds.
