# Research: sources/gcc/gcc/config/pdp11/pdp11.cc

## Purpose
This is the implementation file for the PDP-11 GCC backend. It defines the target hooks, floating-format encoders, prologue/epilogue expansion, cost and addressing models, assembly formatting, shift expansion, register-class behavior, and miscellaneous ABI decisions.

## Important APIs/Data Structures
- Float descriptors: `pdp11_f_format`, `pdp11_d_format` with `encode_*` and `decode_*` helpers.
- Global state: `current_first_parm_offset`.
- Hook implementations registered into `targetm`, including `TARGET_RTX_COSTS`, `TARGET_ADDRESS_COST`, `TARGET_INSN_COST`, `TARGET_FUNCTION_ARG`, `TARGET_RETURN_IN_MEMORY`, `TARGET_TRAMPOLINE_INIT`, `TARGET_LEGITIMATE_ADDRESS_P`, `TARGET_OPTION_OVERRIDE`, and many asm hooks.
- Key worker functions: `pdp11_expand_prologue`, `pdp11_expand_epilogue`, `pdp11_cc_mode`, `pdp11_legitimate_address_p`, `pdp11_register_move_cost`, `pdp11_secondary_reload`, `pdp11_secondary_memory_needed`, `pdp11_conditional_register_usage`, `pdp11_return_in_memory`, `pdp11_function_value`, and the shift helpers.

## Control Flow
- Initialization begins with the target-hook registration block near the top of the file; GCC dispatches backend behavior through those hook pointers.
- Function entry expansion in `pdp11_expand_prologue` saves live CPU/FPU registers, optionally initializes FPU state for `main`, establishes the frame pointer, and allocates locals.
- Address legitimacy and operand-cost decisions flow through `pdp11_legitimate_address_p`, `simple_memory_operand`, `pdp11_addr_cost`, and `pdp11_rtx_costs`, which guide combine, reload, and scheduling heuristics.
- Shift expansion uses `pdp11_expand_shift` for RTL generation and `pdp11_assemble_shift` plus `pdp11_shift_length` for final emission/length modeling, with a special loop fallback for base machines.
- Assembler output paths branch on dialect (`DEC`, `UNIX`, `GNU`) in `pdp11_asm_print_operand`, `print_operand_address`, named section handling, file start/end hooks, and label/reference formatting.
- End-of-file hook wiring is finalized by `struct gcc_target targetm = TARGET_INITIALIZER;`.

## Dependencies
- Pulls in broad GCC backend infrastructure: RTL, target hooks, DF, varasm, calls, expression expansion, and asm output helpers.
- Cooperates with `pdp11.h`, `pdp11-protos.h`, and `pdp11-modes.def`.
- Relies on target option macros such as `TARGET_FPU`, `TARGET_DEC_ASM`, `TARGET_UNIX_ASM`, `TARGET_40_PLUS`, `TARGET_AC0`, and `TARGET_LRA`.

## Integration Points
- Primary executable logic for the PDP-11 backend.
- Provides the concrete meaning behind many tm macros in `pdp11.h`.
- Controls backend-visible ABI behavior such as return-in-memory, trampoline layout, frame layout, and condition-code semantics.

## Risks
- The backend mixes classic macro-era conventions with modern hooks, so changes can be missed if only one side is updated.
- Assembly-dialect branching is pervasive and easy to break for one assembler family while fixing another.
- Addressing legality and float/register restrictions are tight; mistakes can surface as reload failures or invalid asm.
- Shift generation has split logic between RTL expansion, final asm, and length calculation, which must remain consistent.

## Test/Build Signals
- PDP-11 bootstrap or `cc1` build success validates hook wiring and prototypes.
- Assembly tests for DEC vs GNU/UNIX syntax, multiword shifts, float constants, frame setup, and indirect addressing are key.
- Reload/LRA tests and runtime checks for `main` with FPU enabled provide additional coverage.
