# Research: sources/gcc/gcc/config/iq2000/iq2000-protos.h

## Purpose
This header declares the hand-written IQ2000 backend entry points that are shared across the machine description, the main backend implementation, and generic GCC code.

## Important APIs/Data Structures
Key declarations cover address legality and splitting (`iq2000_check_split`, `iq2000_reg_mode_ok_for_base_p`), delay-slot and move emission (`iq2000_fill_delay_slot`, `iq2000_move_1word`), frame and prologue handling (`compute_frame_size`, `iq2000_initial_elimination_offset`, `iq2000_expand_prologue`, `iq2000_expand_epilogue`, `iq2000_expand_eh_return`), branch and compare generation (`iq2000_output_conditional_branch`, `gen_int_relational`, `gen_conditional_branch`), and calling-convention helpers (`init_cumulative_args`, `iq2000_function_value_regno_p`).

## Control Flow
The header itself has no logic, but it defines the callable surface that the backend’s control flow relies on. Generated MD code and generic expansion phases can invoke these functions without including the large implementation file directly.

## Dependencies
It depends on GCC RTL and tree types through `rtx`, `rtx_insn`, `tree`, `machine_mode`, and `CUMULATIVE_ARGS`. The `#ifdef RTX_CODE` and `#ifdef TREE_CODE` guards make it safe to include from contexts where only part of GCC’s type universe is visible.

## Integration Points
This is the formal ABI between `iq2000.cc`, `iq2000.h`, and the generated machine description. It keeps prologue, address-legality, branch printing, and call-lowering routines reachable from other backend subsystems.

## Risks
Prototype drift is the main risk. If declarations here stop matching definitions in `iq2000.cc` or expected signatures in MD-generated code, the backend can fail to compile or, worse, compile with mismatched calling conventions across translation units.

## Test/Build Signals
Compilation of the IQ2000 backend is the first signal because these declarations are heavily referenced. Functional signals come from tests that touch address splitting, delay slots, prologue/epilogue generation, branch lowering, and argument passing.
