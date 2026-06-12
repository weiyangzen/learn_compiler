# Research: sources/gcc/gcc/config/nds32/nds32-protos.h

## Purpose
This header is the exported interface for the NDS32 GCC backend. It centralizes declarations for target hooks, expanders, RTL helpers, scheduling guards, addressing utilities, assembly printers, and backend passes so the NDS32 implementation can be split across many translation units while sharing a stable declaration surface.

## Important APIs/data structures
- Function entry/exit and calling-convention hooks: `nds32_dynamic_chain_address`, `nds32_return_addr_rtx`, `nds32_initial_elimination_offset`, `nds32_init_cumulative_args`, `nds32_expand_prologue`, `nds32_expand_epilogue`, and FPR save/restore helpers.
- Load/store and memory helpers: `nds32_expand_load_multiple`, `nds32_expand_store_multiple`, `nds32_expand_cpymemsi`, `nds32_expand_setmem`, `nds32_expand_strlen`, `nds32_expand_unaligned_load`, `nds32_expand_unaligned_store`.
- Predicate/validation helpers exported from `nds32-predicates.cc`, including `nds32_valid_multiple_load_store_p`, `nds32_valid_stack_push_pop_p`, bit-immediate checks, and `nds32_const_unspec_p`.
- Scheduling guard APIs exported from `nds32-pipelines-auxiliary.cc`, covering N7/N8/E8/N9/N10/Graywolf/N13 hazard checks.
- Branch, move, PIC/TLS/ICT, and addressing helpers such as `nds32_expand_cbranch`, `nds32_expand_movcc`, `nds32_legitimize_pic_address`, `nds32_legitimize_tls_address`, `nds32_legitimize_ict_address`, `nds32_mem_format`, and `nds32_float_mem_operand_p`.
- Assembly-output helpers like `nds32_output_16bit_store`, `nds32_output_float_load`, `nds32_output_call`, `nds32_output_tls_desc`, and many conditional-branch printers.
- Though this file is mostly declarations, it also implicitly defines key shared data structures by reference: `rtx`, `rtx_insn`, `tree`, `CUMULATIVE_ARGS`, `machine_mode`, `enum reg_class`, and several NDS32-specific enums.

## Control flow
- There is no executable control flow in the header; its structure is organizational.
- Declarations are grouped by backend responsibilities:
  - per-function initialization and register allocation
  - stack layout and calling conventions
  - DI/multiple-load/store helper routines
  - scheduling guard predicates
  - bit/constant/address classification helpers
  - branch/move/extv/insv expansion
  - PIC/TLS/ICT relocation handling
  - assembly emission
  - pass construction and miscellaneous utilities later in the file
- The ordering reflects how GCC backends are typically layered: target hooks first, then helper predicates/expanders, then output routines and later pass entry points.

## Dependencies
- This header depends on GCC core types being visible before inclusion: `rtx`, `rtx_insn`, `tree`, `HOST_WIDE_INT`, `machine_mode`, and target-specific enums/types.
- It is coupled to many NDS32 implementation files, notably `nds32-predicates.cc`, `nds32-pipelines-auxiliary.cc`, `nds32-utils.cc`, machine-description generated code, prologue/epilogue support, and assembly emission sources.
- Several declarations rely on enums not defined here, such as `nds32_expand_result_type` and `nds32_16bit_address_type`, so includers must already have the relevant target headers in scope.

## Integration points
- Every NDS32 backend source file that calls cross-file helpers includes this header or depends on declarations transitively exposed from it.
- Generated machine-description code and hand-written backend code both use this interface to call expanders, predicates, and printers.
- Because scheduling guard predicates are declared here, the machine-description pipeline logic can stay decoupled from the implementation details in `nds32-pipelines-auxiliary.cc`.
- Any new backend helper intended for cross-file reuse is expected to be added here, making the header the de facto public API for the NDS32 target port.

## Risks
- The header has no visible include guard in the provided portion, so it likely depends on broader inclusion discipline or guard structure elsewhere; accidental multiple inclusion would be risky if not handled outside the shown excerpt.
- This is a large, manually maintained surface. Signature drift between declarations and definitions would cause build failures, and semantic drift can be harder to detect when many helpers have similar names.
- Tight coupling to GCC internal types means upstream API churn in GCC can force widespread edits here.
- The broad scope makes it easy to expose internal helpers more widely than necessary, increasing maintenance cost and cross-file coupling.

## Test/build signals
- The strongest signal is successful compilation of the full NDS32 backend: any stale or mismatched prototype should fail at compile time.
- Link-time failures would indicate missing definitions for declarations added here.
- Integration tests that exercise branch expansion, prologue/epilogue generation, PIC/TLS handling, scheduling, and assembly printing indirectly validate that this declaration surface still matches the implementation.
