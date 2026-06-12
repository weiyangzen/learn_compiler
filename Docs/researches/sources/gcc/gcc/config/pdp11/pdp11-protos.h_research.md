# Research: sources/gcc/gcc/config/pdp11/pdp11-protos.h

## Purpose
This header declares the public backend interfaces for the PDP-11 target. It is the contract between the target header/machine description and the implementation in `pdp11.cc`.

## Important APIs/Data Structures
- Operand/address helpers: `simple_memory_operand`, `no_side_effect_operand`, `print_operand_address`, `output_addr_const_pdp11`.
- Assembly generators: `output_move_multiple`, `output_jump`, `pdp11_assemble_shift`, `pdp11_shift_length`, `pdp11_cmp_length`.
- ABI/frame helpers: `pdp11_initial_elimination_offset`, `pdp11_expand_prologue`, `pdp11_expand_epilogue`, `pdp11_push_rounding`.
- Register/CC helpers: `pdp11_regno_reg_class`, `pdp11_fixed_cc_regs`, `pdp11_cc_mode`, `pushpop_regeq`, `pdp11_small_shift`.
- Assembler/file helpers: `output_ascii`, `pdp11_asm_output_var`, `pdp11_gen_int_label`, `pdp11_output_labelref`, `pdp11_output_def`, `pdp11_output_addr_vec_elt`.

## Control Flow
- GCC generated code, constraints, and target hooks call these functions indirectly through macros in `pdp11.h` or hook registrations in `pdp11.cc`.
- `#ifdef RTX_CODE` gates declarations needed only in RTL-aware compilation units.

## Dependencies
- Depends on GCC RTL and poly-int types.
- Implementations live mainly in `pdp11.cc`, while machine descriptions consume the declarations.

## Integration Points
- Core bridge file for PDP-11 backend compilation.
- Keeps the target header lightweight by separating declarations from implementation.

## Risks
- Prototype drift would break backend compilation or, worse, silently mismatch hook signatures.
- Several declarations expose handwritten asm emitters and length calculators, so changes need corresponding `.md` coordination.

## Test/Build Signals
- Backend compile success is the immediate signal.
- Any assembly pattern using shifts, multiword moves, prologue/epilogue, or operand printing implicitly exercises these interfaces.
