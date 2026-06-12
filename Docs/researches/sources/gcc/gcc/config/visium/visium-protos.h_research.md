# Research: sources/gcc/gcc/config/visium/visium-protos.h

## Purpose
This header declares the public Visium backend helpers used by machine descriptions, target code, and custom pass registration.

## Important APIs/data structures
- Frame/ABI helpers: `visium_data_alignment`, `visium_init_expanders`, `visium_interrupt_function_p`, `visium_can_use_return_insn_p`, `visium_expand_prologue`, `visium_expand_epilogue`, `visium_epilogue_uses`, `visium_profile_hook`, `visium_hard_regno_rename_ok`, and `visium_initial_elimination_offset`.
- RTL helpers under `#ifdef RTX_CODE`: move preparation, trampoline initialization, delay-slot inspection, hazard bypass, return-address and EH helpers, reload-address legalization, CC-mode selection, branch splitting/output, doubleword splitting, copysign/cstore expansion, block move/set expansion, and register-number extraction.
- Pass hook: `rtl_opt_pass * make_pass_visium_reorg (gcc::context *);`

## Control flow
- The header separates always-visible declarations from RTL-specific ones, mirroring GCC's internal type availability.
- Machine descriptions and backend C++ code call these helpers during expansion, reload, branch lowering, and late RTL cleanup.
- Pass construction is exposed explicitly so `visium-passes.def` can install the backend-specific pass.

## Dependencies
- Depends on GCC internal types such as `tree`, `rtx`, `rtx_insn`, `machine_mode`, and `rtl_opt_pass`.
- Implementations are expected in Visium backend source files outside the listed set.

## Integration points
- This header is the contract surface tying together the Visium backend implementation, the machine description, and pass-table insertion.
- Declarations such as `visium_select_cc_mode`, `output_cbranch`, and `visium_split_cbranch` align directly with the condition-code modes declared in `visium-modes.def`.
- `make_pass_visium_reorg` is the explicit bridge from backend code into GCC's pass manager.

## Risks
- Prototype drift is the main local risk; a mismatch can break backend compilation or pass registration.
- The broad surface area means this header reflects many backend responsibilities, so missing includes or conditional guards can hide failures until specific build units compile.

## Test/build signals
- This file provides strong compile-time coverage because many backend units and generated sources depend on these signatures.
- Verification after rebuild should cover prologue/epilogue generation, branch lowering, reload address handling, delay-slot/reorg behavior, and custom pass registration.
