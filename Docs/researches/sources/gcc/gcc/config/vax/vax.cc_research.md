# Research: sources/gcc/gcc/config/vax/vax.cc

## Purpose
This is the main VAX backend implementation file. It supplies target hook bodies for stack-frame setup, operand printing, address validation, cost modeling, thunk/trampoline emission, DI arithmetic expansion, and calling-convention details.

## Important APIs/data structures
- `struct gcc_target targetm = TARGET_INITIALIZER;` registers the VAX hook set.
- Prologue/CFI helpers: `vax_expand_prologue`, `vax_add_reg_cfa_offset`, and `vax_starting_frame_offset`.
- Driver and ABI helpers: `vax_option_override`, `vax_init_libfuncs`, `vax_function_arg`, `vax_function_arg_advance`, `vax_struct_value_rtx`, and `vax_return_pops_args`.
- Assembly printers and condition-code helpers: `print_operand_address`, `print_operand`, `cond_name`, `rev_cond_name`, `vax_select_cc_mode`, and `vax_cc_modes_compatible`.
- Address/cost logic: `vax_legitimate_address_p`, `vax_mode_dependent_address_p`, `legitimate_constant_address_p`, `vax_address_cost`, and `vax_rtx_costs`.
- Wide arithmetic and move helpers: `split_quadword_operands`, `vax_maybe_split_dimode_move`, `vax_output_int_move`, `vax_output_int_add`, `vax_output_int_subtract`, and `vax_expand_addsub_di_operands`.

## Control flow
- Target initialization at the top remaps numerous generic hooks to VAX-specific implementations, including file start, libfunc setup, address legitimacy, CC compatibility, trampolines, and frame offset calculation.
- `vax_option_override` adjusts floating-point format for G-float targets and delegates subtarget-specific policy through `SUBTARGET_OVERRIDE_OPTIONS`.
- `vax_expand_prologue` computes the callee-saved mask, emits the entry-mask instruction, annotates CFA relationships for saved registers, then allocates local stack space and inserts a scheduling blockage.
- Operand printing decomposes complex VAX addresses into offset/base/index forms, with PIC-specific legality checks and special formatting codes for constants, conditions, and float literals.
- Cost modeling routes instruction selection by estimating literal, address, memory, arithmetic, and floating costs; VAX-specific short literals and addressing modes are encoded directly in the heuristics.
- Address validation splits the problem into nonindexed, indirectable, index-term, and indexable cases, then rejects forms that conflict with PIC restrictions or VAX addressing rules.
- DI arithmetic expansion either emits legacy wide operations or decomposes them into ordered SI operations with carry/borrow handling when `TARGET_QMATH` is active.
- Trampoline and MI-thunk emission produce concrete assembler sequences that match VAX call entry conventions and static-chain passing.

## Dependencies
- Uses GCC core backend infrastructure from headers like `rtl.h`, `emit-rtl.h`, `reload.h`, `optabs.h`, `calls.h`, `output.h`, and `target-def.h`.
- Depends on VAX machine modes declared in `vax-modes.def` and on macros from `vax.h`.
- Relies on generated RTL patterns and helper functions such as `gen_procedure_entry_mask`, `gen_addsi3`, `gen_sync_istream`, and `get_insn_template`.

## Integration points
- Hook bindings near the top make this file the operational center of the VAX backend.
- ELF subtargets alter behavior here through macros such as `SUBTARGET_OVERRIDE_OPTIONS`, `NO_EXTERNAL_INDIRECT_ADDRESS`, and `TARGET_ELF`.
- Machine-description code depends on the exported helper functions for operand output and wide arithmetic lowering.
- Debug/unwind integration is explicit through CFA notes attached during prologue generation.

## Risks
- The frame-layout logic is tightly coupled to VAX CALLG/CALLS conventions; mistakes can corrupt unwind data, debugger interpretation, and returns.
- PIC handling is spread across operand printing, address validation, and ELF subtarget macros, making it easy to introduce inconsistent symbol acceptance rules.
- DI arithmetic lowering mixes many special cases for constants, auto-increment memory, and qmath mode; regressions there can be target-specific and hard to isolate.
- Cost heuristics directly influence instruction selection quality and may also affect correctness when they assume particular literal or address encodings.

## Test/build signals
- Build-time coverage is strong because this file wires many mandatory target hooks and references many generated patterns.
- Backend validation should include prologue/epilogue CFI, PIC vs. non-PIC addressing, qmath DI arithmetic, float literal handling, and emitted assembler for thunks and trampolines.
- Since many helpers return literal assembler templates, assembler acceptance is an important post-build signal.
