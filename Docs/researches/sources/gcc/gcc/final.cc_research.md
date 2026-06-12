# Research: sources/gcc/gcc/final.cc

## Purpose
`final.cc` implements GCC's final RTL-to-assembly path. It computes instruction lengths and branch shortening, emits function prologues/epilogues, scans RTL instructions into target assembler templates, handles debug/source location output, prints operands and address constants, and cleans per-function RTL state after emission.

## Important APIs/Data Structures
- Final state: `current_output_insn`, `debug_insn`, `last_linenum`, `last_columnnum`, `last_filename`, `last_discriminator`, `block_depth`, `app_on`, `final_sequence`, and `current_insn_predicate`.
- Length and alignment state: `insn_lengths`, `insn_addresses_`, `uid_align`, `uid_shuid`, `label_align`, `insn_current_address`, and `insn_last_address`.
- Public output APIs: `init_final`, `shorten_branches`, `final_start_function`, `final`, `final_end_function`, `final_scan_insn`, `output_asm_insn`, `output_operand`, `output_address`, `output_addr_const`, `asm_fprintf`.
- Debug/source helpers: `notice_source_line`, `reemit_insn_block_notes`, `change_scope`, `asm_show_source`, location-view helpers.
- RTL cleanup helpers: `cleanup_subreg_operands`, `alter_subreg`, `walk_alter_subreg`.
- Pass factories: `make_pass_compute_alignments`, `make_pass_shorten_branches`, `make_pass_final`, and `make_pass_clean_state`.

## Control Flow
Alignment computation records per-label alignment preferences from CFG profile and loop information. `shorten_branches` assigns instruction order IDs, initializes estimated lengths and addresses, handles jump-table modes, builds alignment chains, and iterates until variable-length instructions and aligned labels reach a stable address layout.

The final pass starts with `rest_of_handle_final`, which calls `assemble_start_function`, emits the prologue via `final_start_function_1`, emits the body through `final_1`, optionally collects hard-register usage, emits the epilogue, writes exception tables, and finalizes the function. `final_1` walks instructions, sets current addresses from shortening data, optionally prints basic-block comments, and delegates each instruction to `final_scan_insn`.

`final_scan_insn_1` handles notes, barriers, labels, jump tables, asm statements, delayed-branch sequences, peepholes, recognition, operand constraint checks, target prescan/postscan hooks, unwind emission, and final `output_asm_insn` template expansion. The clean-state pass then dumps final RTL if requested, detaches the RTL chain, resets global compilation flags, frees per-function structures, and invalidates instruction lengths.

## Dependencies
- Broad backend dependencies: RTL, CFG, DF, recognition, reload, varasm, output, debug hooks, exception handling, target hooks, function ABI, diagnostics file cache, and DWARF output.
- Generated machine-description data through `insn_data`, `insn-attr.h`, `insn-config.h`, and target macros such as `ASM_OUTPUT_ALIGN`, `CASE_VECTOR_SHORTEN_MODE`, `FINAL_PRESCAN_INSN`, and `ADJUST_INSN_LENGTH`.
- Global compiler state such as `cfun`, `current_function_decl`, `asm_out_file`, `crtl`, and debug/profile flags.

## Integration Points
- `output.h` declares many of this file's public functions for target code and other backend stages.
- Target backends supply prologue/epilogue hooks, operand printers, address printers, unwind hooks, profiling hooks, and assembler dialect behavior.
- Debug backends receive source lines, lexical blocks, variable locations, inline entries, labels, prologue/epilogue boundaries, and function declarations.
- Pass manager invokes the alignment, shortening, final, and clean-state RTL passes through the factory functions.
- Branch shortening and final output share instruction length/address state with generated attributes and target output templates.

## Risks
- Final output is highly target-sensitive; wrong target hooks, constraints, or template `%` codes become assembler errors or internal errors late in compilation.
- Branch shortening must converge with conservative alignment fuzzing; underestimates can produce out-of-range branches or jump-table modes.
- Debug location views and lexical block notes are interleaved with final emission, so missed notes can cause compare-debug differences or poor debug info.
- Peephole splitting during final emission is constrained by length-attribute assumptions and can invalidate address information if used incorrectly.
- Global mutable state (`app_on`, source-line tracking, `current_output_insn`, `final_sequence`) makes recursive and delayed-branch paths delicate.

## Test/Build Signals
- Build signals include successful compilation of generated instruction-output code and target backends that call these APIs.
- Functional signals include correct assembly output, accepted assembler input, stable branch ranges, and valid jump-table encodings across optimization levels.
- Debug signals include correct line tables, variable locations, block scopes, and compare-debug stability.
- Dump and diagnostic signals include `-dA`, `-dp`, `-fverbose-asm`, `-fdump-final-insns`, `fatal_insn_not_found`, and operand-lossage messages.
