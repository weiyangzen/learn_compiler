# Research: sources/gcc/gcc/config/mcore/mcore.cc

## Purpose
`mcore.cc` is the main MCore backend implementation file. It installs MCore target hooks, defines register classes and ABI helpers, emits operand and address syntax, performs constant-cost and instruction-selection support, lays out stack frames, expands prologues/epilogues and block moves, handles DLL-style symbol attributes, validates addresses/constants, and runs a late conditionalization reorg pass.

## Important APIs/Data Structures
Important state and structures:
- `regno_reg_class[]` maps hard registers to MCore register classes.
- `struct mcore_frame` captures frame layout pieces: varargs spill area, callee-save size/mask, locals, outgoing args, padding, staged growth steps, and offsets.
- `cond_type` drives late conditionalization decisions.
- `targetm = TARGET_INITIALIZER` registers many hooks including operand printing, section encoding, ABI hooks, trampolines, option override, address validation, and reorg.

High-value exported APIs include:
- ABI/prologue: `mcore_expand_prolog`, `mcore_expand_epilog`, `mcore_initial_elimination_offset`, `mcore_function_value`
- argument passing: `mcore_num_arg_regs`, `mcore_function_arg`, `mcore_function_arg_advance`, `mcore_arg_partial_bytes`, `mcore_setup_incoming_varargs`
- reload/addressing: `mcore_secondary_reload_class`, `mcore_reload_class`, `mcore_legitimate_address_p`, `mcore_hard_regno_mode_ok`
- symbol/section support: `mcore_encode_section_info`, `mcore_unique_section`, `mcore_external_libcall`, `mcore_strip_name_encoding`
- trampoline and nested-function support: `mcore_asm_trampoline_template`, `mcore_trampoline_init`
- optimization/output helpers: `mcore_output_*`, `mcore_expand_block_move`, `mcore_reorg`

## Control Flow
The file has several important control-flow pipelines.

### Target initialization
At file scope, `TARGET_*` macros bind GCC hook slots to MCore helpers. Once `targetm` is initialized, GCC routes generic backend operations into these functions.

### Frame layout and prologue/epilogue
1. `layout_mcore_frame` computes varargs spill size, saved-register mask via `calc_live_regs`, local/outgoing sizes, alignment padding, and a staged stack-growth plan in `growth[]`.
2. `mcore_expand_prolog` calls `layout_mcore_frame`, optionally emits callgraph frame metadata, short-circuits for `naked` functions, grows the stack in one or more stages, homes varargs registers, saves callee-saved registers, and establishes a frame pointer when required.
3. `mcore_expand_epilog` recomputes layout, restores `sp` from `fp` when needed, reloads saved registers, shrinks the stack using the recorded growth phases, and finalizes the return path.
4. `mcore_initial_elimination_offset` derives argument/frame/stack pointer elimination distances from the same frame layout.

### Argument and return ABI
1. `mcore_num_arg_regs` computes how many word slots an argument consumes unless `must_pass_in_stack` forces memory passing.
2. `mcore_function_arg` and `mcore_function_arg_advance` walk the six argument registers, respecting 8-byte alignment through `ROUND_REG`.
3. `handle_structs_in_regs` builds `PARALLEL` RTX forms for odd-sized BLKmode structs that spill across multiple registers.
4. `mcore_function_value` applies function-mode promotion and reuses `handle_structs_in_regs` for return values.

### DLL/export name handling
1. Attribute table registration exposes `dllexport`, `dllimport`, and `naked`.
2. `mcore_encode_section_info` checks attributes, rewrites symbol names through `mcore_mark_dllexport` or `mcore_mark_dllimport`, and can undo stale dllimport encoding on later definitions.
3. `mcore_strip_name_encoding` removes the `@e.` or `@i.` prefixes for assembler-visible names.

### Late optimization
1. `mcore_reorg` resets varargs state, skips work at `-O0`, and calls `conditionalize_optimization`.
2. `conditionalize_optimization` scans RTL and rewrites suitable basic instruction sequences through `conditionalize_block` and `emit_new_cond_insn`.

## Dependencies
Direct dependencies visible in the file include GCC backend subsystems:
- RTL and emit APIs: `rtl.h`, `emit-rtl.h`, `expr.h`, `explow.h`, `cfgrtl.h`
- tree/ABI layers: `tree.h`, `calls.h`, `stor-layout.h`, `attribs.h`, `stringpool.h`
- dataflow and registers: `df.h`, `regs.h`
- assembly/section interfaces: `varasm.h`, `output.h`
- target macros from `mcore.h`

Within the subset, it depends heavily on:
- `mcore.h` for ABI constants, register classes, stack layout macros, and assembler conventions
- `mcore-protos.h` as the prototype mirror
- `mcore-elf.h` consumers for export-name helpers

## Integration Points
- GCC target hook table through `targetm`
- machine description patterns invoked by helpers like `gen_movsi`, `gen_store_multiple`, `gen_subsi3`
- ELF/object emission via `mcore-elf.h` and generic asm output hooks
- front-end attribute processing via `TARGET_GNU_ATTRIBUTES`
- generic argument passing and return logic through `targetm.calls.*`
- nested function support through trampoline hooks

## Risks
- Frame layout is highly tuned and staged; small changes to alignment or save ordering can break elimination offsets, varargs homing, or unwind expectations.
- The varargs setup contains an explicit workaround comment for a bug in argument handling, which signals fragile ABI behavior.
- DLL import/export support is implemented by symbol-name rewriting; stale encodings or mismatched symbol forms can produce subtle linkage bugs.
- `mcore_reorg` performs late RTL rewrites, so it is sensitive to assumptions about surrounding optimization passes and instruction notes.
- `mcore_legitimate_address_p` is intentionally narrow, which is safe for codegen but can increase reload pressure or reject new addressing patterns introduced elsewhere.
- `naked` functions bypass prologue/epilogue generation and warning diagnostics, pushing correctness entirely to handwritten assembly.

## Test/Build Signals
- Successful MCore builds require this file to satisfy target hook linkage through `targetm`.
- ABI-sensitive tests should exercise: mixed register/stack arguments, odd-sized struct passing, varargs, nested functions, and `naked` functions.
- Assembly output should show expected save/restore sequences, encoded or stripped DLL names, and proper section selection for unique sections.
- Optimization tests should detect conditionalized instruction sequences after `mcore_reorg`.
- Compile-time assertions like `gcc_assert` in frame layout and register-packing code provide immediate failure signals if invariants are violated.
