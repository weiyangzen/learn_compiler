# Research: sources/gcc/gcc/config/mips/mips-protos.h

## Purpose
This header is the central declaration surface for the MIPS backend. It defines key enums for symbol and call classification and declares a large set of MIPS-specific helper functions used across address lowering, move expansion, calls, prologues, assembly output, vector handling, and instruction formatting.

## Important APIs/Data Structures
- Classification enums: `mips_symbol_context`, `mips_symbol_type`, `mips_loadgp_style`, `mips_call_type`, and `mips_split_type`.
- Important declarations include symbol/address helpers (`mips_symbolic_constant_p`, `mips_got_load`, `mips_unspec_address`), move/call helpers (`mips_emit_move`, `mips_expand_call`, `mips_split_call`), ABI/prologue helpers (`mips_init_cumulative_args`, `mips_expand_prologue`, `mips_expand_epilogue`, `mips_current_loadgp_style`), assembly/output hooks (`mips_output_external`, `mips_declare_object_name`, `mips_finish_declare_object`), and vector/branch output helpers (`mips_gen_const_int_vector`, `mips_output_conditional_branch`, `mips_output_division`, `mips_msa_output_shift_immediate`).
- `NUM_SYMBOL_TYPES` gives the size of the symbol-type space.

## Control Flow
The header itself has no executable logic, but it exposes the backend's decomposition: address classification feeds RTL lowering, move/call expansion feeds instruction generation, ABI helpers feed argument and frame handling, and output helpers feed final assembly emission.

## Dependencies
- Depends on GCC core types such as `rtx`, `tree`, `machine_mode`, `rtx_insn`, `CUMULATIVE_ARGS`, and backend enums like `reg_class` and `rtx_code`.
- Closely coupled to MIPS backend implementation files that provide these declarations.

## Integration Points
- Shared across almost every MIPS backend compilation unit.
- Defines the interface between target-specific implementation files and the generic GCC backend framework.

## Risks
- Because this is a broad API surface, declaration drift is a major maintenance risk.
- The enums encode backend invariants for relocation styles, GP setup, call kinds, and split policy; mismatches with implementations would cause subtle code-generation bugs.

## Test/Build Signals
The strongest signal is successful compilation/linkage of the full MIPS backend. Secondary signals come from broad target test coverage, since nearly all MIPS code-generation paths transit declarations from this header.
