# Research: sources/gcc/gcc/config/xtensa/xtensa-protos.h

## Purpose
This header declares the Xtensa backend’s externally referenced helper functions. It is the public prototype surface for instruction predicates, expansion helpers, frame/ABI routines, config accessors, and pass factories implemented mostly in `xtensa.cc`.

## Important APIs/data structures
- Immediate and addressing predicates: `xtensa_simm8`, `xtensa_simm12b`, `xtensa_mem_offset`, `smalloffset_address_p`, `constantpool_address_p`.
- Expansion/output helpers: `xtensa_expand_conditional_branch`, `xtensa_emit_call`, `xtensa_output_literal`, `print_operand`, `print_operand_address`.
- ABI/frame interfaces: `init_cumulative_args`, `compute_frame_size`, `xtensa_expand_prologue`, `xtensa_initial_elimination_offset`.
- Pass/config interfaces: `xtensa_get_config_strings`, `make_pass_xtensa_largeconst1`, `make_pass_xtensa_largeconst2`.

## Control flow
The header itself has no control flow. It uses `#ifdef RTX_CODE` and nested `#ifdef TREE_CODE` to expose subsets of declarations only when the including translation unit has the relevant RTL or tree types available.

## Dependencies
It depends on GCC core typedefs like `rtx`, `machine_mode`, `CUMULATIVE_ARGS`, and `rtl_opt_pass`. The conditional declarations reduce include-order pressure for consumers that may not have all frontend/backend type definitions loaded.

## Integration points
Machine descriptions, target support files, and possibly generic GCC components include this header to call into Xtensa-specific logic. It is effectively the ABI boundary of `xtensa.cc` within the GCC source tree.

## Risks
Prototype drift is the primary risk: if implementations change signatures without synchronized updates here, build failures follow. The conditional declaration model also means include-order mistakes can hide needed prototypes.

## Test/build signals
The best signal is successful compilation of all Xtensa backend users under strict warnings. Any mismatch usually appears immediately as a compile-time type or declaration error.
