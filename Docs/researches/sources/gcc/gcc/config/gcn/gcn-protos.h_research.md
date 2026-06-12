# Research: sources/gcc/gcc/config/gcn/gcn-protos.h

## Purpose
This header is the shared declaration surface for the GCN backend. It exposes assembler helpers, builtin lookup, prologue/epilogue emitters, address/move legality helpers, OpenACC support hooks, argument initialization, and several inline mode predicates used across the backend.

## Important APIs/data structures
- Assembly/debug hooks: `gcn_asm_output_symbol_ref`, `gcn_asm_weaken_decl`, `gcn_hsa_declare_function_name`, `gcn_dwarf_register_number`, `print_operand`, `print_operand_address`.
- Builtin and expansion hooks: `gcn_builtin_decl`, `gcn_expand_*`, `gcn_vec_constant`, `gcn_convert_mask_mode`, `gcn_valid_cvt_p`.
- Register/move/address legality helpers: `gcn_can_split_p`, `gcn_constant*_p`, `gcn_flat_address_p`, `gcn_global_address_p`, `gcn_mode_code_base_reg_class`, `gcn_regno_mode_code_ok_for_base_p`, `gcn_regno_reg_class`, `regno_ok_for_index_p`, `gcn_valid_move_p`, `gcn_sgpr_move_p`, `gcn_vgpr_move_p`.
- OpenACC/OpenMP hooks: `gcn_goacc_adjust_private_decl`, `gcn_goacc_create_worker_broadcast_record`, `gcn_goacc_reduction`, `gcn_oacc_dim_pos`, `gcn_oacc_dim_size`, `make_pass_omp_gcn`.
- Calling-convention support: `gcn_initial_elimination_offset`, `gcn_init_cumulative_args`.
- Conversion classifier: `enum gcn_cvt_t`.
- Inline mode predicates: `vgpr_1reg_mode_p`, `sgpr_1reg_mode_p`, `vgpr_2reg_mode_p`, `vgpr_4reg_mode_p`, `vgpr_vector_mode_p`, `sgpr_2reg_mode_p`.

## Control flow
The header itself has no runtime logic except the inline predicates:
- The inline predicates normalize vector modes to their element type where needed and then test whether a mode fits one, two, or four VGPRs or one/two SGPRs.
- The remaining declarations provide a contract so machine descriptions, multiple backend source files, and target headers can call into one another without circular inclusion of implementation files.

## Dependencies
- Requires GCC backend type definitions (`rtx`, `tree`, `machine_mode`, `addr_space_t`, `gcall`, `gcc::context`, etc.).
- Some declarations are guarded by `#ifdef TREE_CODE`, allowing use in lower-level compilation contexts where tree support may be unavailable.
- Couples to many implementation files across the GCN backend, not just the files listed here.

## Integration points
- Shared interface header for most of the GCN backend.
- Used by assembly-emission code, RTL expanders, tree/OpenACC lowering, and target-pass construction.
- The inline mode predicates are likely consumed in performance-sensitive legality checks where a full function call would be overkill.

## Risks
- Because this file spans many subsystems, signature drift can cause broad build breakage.
- The `print_operand` names are generic and could conflict if inclusion discipline is poor.
- Inline legality predicates encode assumptions about register packing; changing them without updating machine descriptions would create subtle codegen bugs.

## Test/build signals
- Clean backend compilation is the immediate signal.
- Functional tests should exercise exposed helpers indirectly via assembly formatting, OpenACC lowering, register allocation, and move/addressing legality across multiple GCN devices.
