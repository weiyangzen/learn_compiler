# Research: sources/gcc/gcc/config/bfin/bfin.cc

## Purpose
`bfin.cc` is the primary implementation file for the Blackfin GCC backend. It owns calling convention logic, prologue/epilogue generation, PIC/FDPIC address handling, address legality and costs, operand printing, hardware-loop lowering, post-reload reorganization, silicon-anomaly workarounds, builtin registration/expansion, attribute handling, and final `targetm` hook registration.

## Important APIs/Data Structures
- `struct machine_function`: per-function flags for discovered hardware loops and loop-register-clobbering memcpy expansion.
- Global RTX objects `bfin_cc_rtx` and `bfin_rets_rtx`.
- Calling-convention helpers: `init_cumulative_args`, `bfin_function_arg`, `bfin_arg_partial_bytes`, `bfin_pass_by_reference`, `bfin_return_in_memory`, `bfin_struct_value_rtx`.
- Frame/prologue helpers: `must_save_p`, `expand_prologue_reg_save`, `expand_epilogue_reg_restore`, `do_link`, `do_unlink`, `bfin_expand_prologue`, `bfin_expand_epilogue`.
- Addressing and move helpers: `legitimize_pic_address`, `effective_address_32bit_p`, `bfin_legitimate_address_p`, `expand_move`, `split_load_immediate`.
- Reorg/workaround pipeline: `bfin_reorg_loops`, `bfin_gen_bundles`, `workaround_speculation`, `workaround_rts_anomaly`, `bfin_reorg`.
- Builtin machinery: `enum bfin_builtins`, `bfin_init_builtins`, `builtin_description`, `bfin_expand_builtin`.
- Final hook table: the `TARGET_*` macro bindings ending in `struct gcc_target targetm = TARGET_INITIALIZER;`.

## Control Flow
- Early backend setup initializes file output state and machine status, then `bfin_option_override()` resolves CPU-dependent workarounds and option legality.
- During RTL expansion, calling convention functions choose argument/result locations, while move/call/address helpers legalize operations for Blackfin constraints and PIC/FDPIC models.
- Prologue/epilogue expansion computes which registers to save, emits compact push/pop-multiple sequences where possible, handles interrupt/exception variants, and supports stack-limit checking.
- After reload, `bfin_reorg()` drives a backend-specific late pipeline: optional sched2 preparation, bundle creation, hardware-loop rewriting, speculative-load/sync workaround insertion, variable-tracking note repair, and RTS anomaly padding.
- Builtins are registered during target init and later expanded either through generic description tables or custom multi-insn sequences for complex DSP operations.

## Dependencies
- Includes a broad cross-section of GCC internals: RTL, CFG, scheduling, builtins, cgraph, varasm, optabs, hw-doloop, dump infrastructure, and target hook support.
- Depends on Blackfin target definitions and register naming from headers and machine descriptions not inspected here.
- Uses anomaly flags declared in [`bfin-protos.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/bfin/bfin-protos.h) and CPU identity from [`bfin-opts.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/bfin/bfin-opts.h).
- Relies on target modes defined in [`bfin-modes.def`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/bfin/bfin-modes.def), especially `PDImode`, `V2PDImode`, and `V2HImode`.

## Integration Points
- Implements nearly all Blackfin target hooks, including builtins, scheduling costs, calling convention, address legality, reorg, thunk emission, trampolines, and register usage.
- Coordinates tightly with the machine description via generated `CODE_FOR_*` patterns, `get_attr_type`, and builtin instruction selection.
- Bridges frontend attributes to backend behavior with `bfin_attribute_table`, including interrupt-handler classes, `longcall`/`shortcall`, and L1/L2 section placement.
- The speculation and RTS workarounds connect silicon errata policy directly to late code layout and branch emission.

## Risks
- This file mixes many backend phases in one place. Local changes can affect ABI, assembly syntax, scheduler assumptions, late CFG-sensitive transformations, and builtin semantics simultaneously.
- The interrupt/exception prologue logic is especially risk-prone because it combines attribute semantics, silicon workarounds, register-save policy, and special return registers.
- `bfin_reorg()` performs multiple destructive late passes. Any inconsistency in bundle annotations, branch transformations, or hardware-loop rewriting can corrupt debug info or final control flow.
- FDPIC and ID shared-library support add a second major codegen mode; call expansion, PIC register handling, trampoline emission, and integer assembly all have special cases for it.
- Builtin expansion includes several custom multi-insn DSP sequences with accumulator and vector modes. These are hard to validate without targeted tests.

## Test/Build Signals
- Build signal: this file must compile with generated `CODE_FOR_*` patterns and register/mode tables from the Blackfin MD pipeline.
- High-value regressions include:
  - calling convention and varargs tests
  - interrupt/exception handler prologue/epilogue tests
  - PIC/FDPIC and shared-library call tests
  - hardware-loop formation and fallback tests
  - speculation/RTS anomaly workaround tests
  - builtin codegen tests for vector and accumulator operations
- The presence of dump-file logging in loop/workaround paths is a useful development signal for backend debugging builds.
