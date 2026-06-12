# Research: sources/gcc/gcc/config/mcore/mcore-protos.h

## Purpose
This header exposes the MCore backend entry points implemented in `mcore.cc` to the rest of the GCC target machinery. It is effectively the public symbol contract for prologue/epilogue generation, argument ABI handling, address validation, operand printing, block moves, DLL attribute support, and return-value logic.

## Important APIs/Data Structures
The main content is the exported function list. High-value groups are:
- Prologue/epilogue and ABI: `mcore_expand_prolog`, `mcore_expand_epilog`, `mcore_initial_elimination_offset`, `mcore_num_arg_regs`, `mcore_function_value`, `mcore_naked_function_p`
- Constant and instruction helpers: `mcore_const_ok_for_inline`, `const_ok_for_mcore`, `mcore_const_trick_uses_not`, `mcore_num_ones`, `mcore_num_zeros`
- Addressing/reload helpers: `mcore_symbolic_address_p`, `mcore_r15_operand_p`, `mcore_secondary_reload_class`, `mcore_reload_class`, `mcore_is_same_reg`, `mcore_arith_S_operand`
- Output helpers: `mcore_output_jump_label_table`, `mcore_output_bclri`, `mcore_output_bseti`, `mcore_output_cmov`, `mcore_output_call`, `mcore_output_move`, `mcore_output_movedouble`, `mcore_output_andn`
- Expansion and lowering: `mcore_expand_insv`, `mcore_expand_block_move`, `mcore_gen_compare`
- DLL name markers: `mcore_dllexport_name_p`, `mcore_dllimport_name_p`

Conditional compilation gates the declarations on `TREE_CODE`, `RTX_CODE`, and `HAVE_MACHINE_MODES`, mirroring GCC header inclusion patterns.

## Control Flow
There is no executable logic here. Control flow relevance comes from how the declarations partition the backend API:
1. generic target macros and machine descriptions call these helpers
2. `mcore.h` macros route ABI and reload decisions into the declared functions
3. `mcore-elf.h` uses the dllexport probe directly during assembly emission

## Dependencies
Dependencies are implicit through the parameter types:
- GCC RTL types like `rtx`, `rtx_insn`, `machine_mode`, `RTX_CODE`
- tree types like `const_tree`
- register allocator types like `enum reg_class`

The header also assumes the implementation file remains the authoritative source for symbol signatures.

## Integration Points
This header is the handshake between:
- `mcore.h` macro definitions and `mcore.cc` implementations
- ELF-specific assembly macros in `mcore-elf.h`
- GCC core code that invokes target hooks or MD helper functions

## Risks
- Because the declarations are manually maintained, signature drift against `mcore.cc` is the primary risk.
- The conditional declaration blocks mean include ordering matters; missing `TREE_CODE` or `RTX_CODE` definitions can hide needed prototypes.
- Some functions return plain `int` for boolean semantics, which can preserve old ABI compatibility but reduces type clarity.

## Test/Build Signals
- Compile-time success of MCore target files is the main signal; missing or mismatched declarations would surface as type or linkage errors.
- Consumers like `mcore-elf.h` depending on `mcore_dllexport_name_p` provide a direct build integration check.
- No runtime diagnostics are present in the header itself.
