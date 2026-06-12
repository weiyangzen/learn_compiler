# Research: sources/gcc/gcc/config/pru/pru.cc

## Purpose
Implements most PRU backend behavior for GCC: frame layout, calling convention helpers, address legitimacy, asm formatting, builtin expansion, libcall naming, and the PRU-specific machine reorg pass for low-overhead loops.

## Important APIs/data structures
- `machine_function`: per-function frame state (`save_mask`, sizes, doloop tag tracking).
- `pru_ctable[32]`: global CTABLE mapping used for constant-table addressing.
- Target hook implementations such as `pru_compute_frame_layout`, `pru_function_arg`, `pru_expand_builtin`, `pru_init_libfuncs`, `pru_reorg`, `pru_print_operand`, and `pru_addr_space_legitimate_address_p`.
- Doloop helper structs `pru_doloop_begin`, `pru_doloop_end`, and `pru_doloop`.

## Control flow
Backend setup flows through `TARGET_INITIALIZER` at the end of the file, wiring PRU hooks into GCC. During compilation, frame layout is computed, register save/restore code is emitted, argument placement is decided, and address expressions are validated/rewritten. Builtin calls expand through `pru_expand_builtin`, while floating-point libcall handling is redirected through `pru_init_libfuncs` and `pru_expand_fp_compare`. Late in RTL, `pru_reorg` analyzes generated doloop patterns and rewrites them either into PRU `LOOP` form or explicit decrement-and-branch sequences.

## Dependencies
Heavy dependence on GCC backend internals: RTL, optabs, reload state, `df` dataflow, insn attributes, `target-def.h`, and PRU-specific prototypes from `pru-protos.h`. It also assumes matching machine description patterns such as `gen_pruloop`, `gen_pru_halt`, `gen_pru_lmbd`, multiple delay-cycle patterns, and multi-register load/store generators.

## Integration points
This file is the concrete implementation behind many policy macros declared in `pru.h`. It integrates with libgcc/libgloss naming via ABI-specific helper symbols like `__pruabi_*`, with front-end attributes via `TARGET_INSERT_ATTRIBUTES`, and with late code generation through operand printers and section hooks.

## Risks
The file centralizes many backend contracts, so mismatches with `.md` patterns, `pru.h`, or ABI libraries can fail far from the source of the bug. Several paths assume post-reload conditions or exact register availability. The loop rewriter is particularly delicate because it depends on instruction lengths, label reachability, and tied `doloop_begin/end` patterns.

## Test/build signals
There are no self-tests in the file. Regressions usually surface as PRU bootstrap failures, invalid asm output, ABI/libcall link errors, or RTL ICEs in reload/reorg. Doloop, CTABLE, builtin, and address-space behavior need target-specific compile tests to be trusted.
