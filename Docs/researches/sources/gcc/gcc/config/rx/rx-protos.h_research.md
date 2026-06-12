# Research: sources/gcc/gcc/config/rx/rx-protos.h

## Purpose
This header exposes the RX backend's public declarations, including prologue and epilogue expansion hooks, RTL helper functions, an RAII-style atomic-sequence helper, and small inline analysis templates used during instruction reasoning.

## Important APIs/Data Structures
- Core backend entry points include `rx_can_use_simple_return`, `rx_expand_epilogue`, `rx_expand_prologue`, `rx_initial_elimination_offset`, and interrupt helpers `is_interrupt_func` and `is_fast_interrupt_func`.
- `rx_atomic_sequence` is a scoped helper class whose constructor and destructor are meant to emit the header and footer of an atomic sequence automatically.
- Under `#ifdef RTX_CODE`, the header declares many RTL-facing helpers such as `rx_adjust_insn_length`, `rx_align_for_label`, `rx_emit_stack_popm`, `rx_emit_stack_pushm`, `rx_gen_move_template`, `rx_select_cc_mode`, `rx_split_cbranch`, `rx_split_double_move`, and `rx_relax_double_operands`.
- `struct set_of_reg` records the stop instruction, the `SET` rtx, and the source expression found by register-set analysis.
- The inline templates `rx_find_set_of_reg(...)` and `rx_find_use_of_reg(...)` walk instruction streams using a caller-supplied stepping function.

## Control Flow
This header contains real inline control flow in the two templates. `rx_find_set_of_reg(...)` iterates over instructions, skips barriers and debug/non-insn nodes, tracks the first relevant register set, optionally follows register-to-register copies, and normalizes certain null-set corner cases before returning. `rx_find_use_of_reg(...)` performs a similar walk to find the next use or call-clobber reference of a register. The rest of the file is declaration-oriented.

## Dependencies
- The non-RTL portion depends on GCC tree types like `const_tree`.
- The RTL portion depends on `RTX_CODE`, `rtx`, `rtx_insn`, `machine_mode`, `align_flags`, and helpers such as `REG_P`, `BARRIER_P`, `INSN_P`, `DEBUG_INSN_P`, `reg_set_p`, `set_of`, `CALL_P`, `SUBREG_P`, and `find_reg_fusage`.
- The class definition implies this header must be compiled as C++ in the contexts that consume it.

## Integration Points
- This header is the contract between RX backend implementation files and any other code that needs RX-specific backend hooks.
- The inline templates provide reusable local dataflow queries without forcing every caller to duplicate instruction-walk logic.
- The atomic-sequence class is an integration point between frontend-visible function attributes and low-level code emission for atomic regions.

## Risks
- The header mixes simple declarations with nontrivial inline templates, so changes can alter backend behavior without touching implementation files.
- The comments mark parts of the helper logic as copied from SH and suggest they belong elsewhere, which is a maintenance smell.
- Because the templates reason about instruction streams directly, subtle RTL invariants or stepping-function mistakes can lead to silent misanalysis.

## Test/Build Signals
- A build signal is whether both the plain declaration path and the `RTX_CODE` path compile cleanly in the expected translation units.
- Useful validation includes backend tests for branch splitting, move relaxation, and register-tracking helpers, especially cases involving calls, barriers, debug insns, and subregs.
