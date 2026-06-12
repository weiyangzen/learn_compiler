# Research: sources/gcc/gcc/config/nvptx/nvptx.cc

## Purpose
This is the primary GCC backend implementation for the NVPTX target. It translates GCC middle-end and RTL decisions into PTX-specific calling convention behavior, PTX text emission, target hook implementations, builtin expansion, OpenACC/OpenMP offload lowering, SIMT-aware control-flow repair, and backend-specific post-reload style reorganization for a target that intentionally skips normal register allocation.

## Important APIs/data structures
- `enum nvptx_data_area` and the `SYMBOL_DATA_AREA`/`SET_SYMBOL_DATA_AREA` macros classify symbols into PTX memory spaces such as global, shared, local, const, and param, feeding later section/address formatting decisions.
- Global hash tables `declared_libfuncs_htab`, `declared_fndecls_htab`, and `needed_fndecls_htab` deduplicate PTX declarations that must be emitted before file end.
- Shared-memory bookkeeping state such as `oacc_bcast_*`, `worker_red_*`, `vector_red_*`, `gang_private_shared_*`, and `global_lock_var` records target-wide buffers needed for worker/vector broadcasts, reductions, gang-private storage, and lock-based large reductions.
- `machine_function` state from `nvptx.h` is initialized here via `nvptx_init_machine_status` and then populated during expansion and emission to track outgoing call arguments, soft-stack state, SIMT predicates, partition sizes, reduction partitions, and per-function OpenACC/SIMT frame requirements.
- Option and ISA helpers such as `first_ptx_version_supporting_sm`, `default_ptx_version_option`, `handle_ptx_version_option`, and `nvptx_option_override` reconcile `-misa`, `-mptx`, optimization defaults, OpenACC incompatibilities, and backend-global symbols.
- Calling convention hooks including `nvptx_function_arg`, `nvptx_function_arg_advance`, `nvptx_pass_by_reference`, `nvptx_return_in_memory`, `nvptx_libcall_value`, and `nvptx_expand_call` define how parameters and returns are represented in PTX params/registers and how calls are materialized.
- PTX emission helpers such as `nvptx_declare_function_name`, `nvptx_output_return`, `nvptx_print_operand`, `nvptx_file_start`, `nvptx_file_end`, and `nvptx_record_offload_symbol` are the main assembler-text generation surface.
- SIMT/OpenACC subsystems are centered on `populate_offload_attrs`, `nvptx_discover_pars`, `nvptx_process_pars`, `nvptx_neuter_pars`, `nvptx_reorg_uniform_simt`, `nvptx_goacc_validate_dims`, and the `nvptx_goacc_reduction_*` family.
- Builtins are registered in `nvptx_init_builtins` and lowered in `nvptx_expand_builtin`, covering shuffle, shared-address lookup, compare-and-swap, memory barriers, barrier reductions, and bit-reverse operations.
- The file ends by binding a large set of GCC target hooks to NVPTX implementations through `TARGET_*` macro overrides and `struct gcc_target targetm = TARGET_INITIALIZER`.

## Control flow
`nvptx_option_override` runs early and sets backend invariants: it installs the machine-function allocator, validates `-misa`/`-mptx`, forces flags needed by PTX emission, allocates backend-global shared-memory symbols, and enables implied target flags such as soft stack and uniform SIMT under `-mgomp`.

During lowering, argument/return hooks decide whether values travel in PTX parameters, need promotion, or must be passed/returned indirectly. Call expansion (`nvptx_call_args`, `nvptx_end_call_args`, `nvptx_expand_call`) records call metadata and materializes call sequences while tracking features like variadic calls and static chains that influence frame setup.

Function emission starts in `nvptx_declare_function_name`. It writes the PTX prototype, handles OpenMP entrypoint wrapping through `write_omp_entry`, declares frame/soft-stack/SIMT local storage, restores partition registers if needed, allocates PTX pseudo-register declarations, and emits axis or uniform-SIMT predicate initialization. `nvptx_function_end` closes the textual PTX body, while `nvptx_output_return` stores a return value into the PTX output param before returning.

Late backend cleanup happens in `nvptx_reorg`. That pass rebuilds basic-block mappings, threads prologue/epilogue insns, splits blocks around fork/join constructs, runs DF liveness, drops dead pseudo declarations, applies uninitialized-register workarounds, discovers offload partition regions, inserts neutering/state propagation, rewrites subregs, optionally repairs uniform-SIMT execution, and finally applies PTX JIT bug workarounds.

OpenACC-specific validation and lowering runs in several layers. `nvptx_goacc_validate_dims` clamps gang/worker/vector settings to PTX hardware limits and warns when requested dimensions are replaced. `nvptx_goacc_reduction` dispatches internal reduction calls to setup/init/fini/teardown helpers, which either use warp shuffles, shared-memory reduction buffers, or CAS/lock-based global-memory updates depending on reduction level and data width. Gang-private variable expansion uses `nvptx_goacc_adjust_private_decl` plus `nvptx_goacc_expand_var_decl` to carve out offsets inside a shared-memory block.

File-level output starts with `nvptx_file_start`, which emits PTX version, target SM, and address size. File shutdown in `nvptx_file_end` flushes deferred function declarations, emits shared-memory buffer definitions, and conditionally declares external soft-stack or uniform-SIMT shared arrays when referenced.

## Dependencies
- GCC backend core headers: `backend.h`, `target.h`, `rtl.h`, `emit-rtl.h`, `recog.h`, `output.h`, `varasm.h`, `calls.h`, `cfgrtl.h`, `df.h`, `regs.h`, `optabs.h`, `memmodel.h`, and many others provide the RTL, CFG, DF, and target-hook infrastructure this file plugs into.
- GCC middle-end/OpenMP/OpenACC support: `gimple.h`, `omp-general.h`, `omp-low.h`, `omp-offload.h`, `gomp-constants.h`, `internal-fn.h`, `gimple-iterator.h`, and SSA/tree headers support dimension validation, offload attributes, and reduction lowering.
- Target-local generated and declarative inputs: `tm_p.h`, `tm-preds.h`, `tm-constrs.h`, `nvptx-sm.def`, and `target-def.h`.
- C++ runtime pieces from the standard library are used minimally, notably `std::stringstream` for deferred PTX declaration assembly.

## Integration points
- GCC target hook table integration is explicit at the end of the file, including option override, argument passing, builtin registration/expansion, asm emission, machine-dependent reorg, OpenACC validation/reduction hooks, vectorization preferences, libc capability checks, and function-context reset hooks.
- `mkoffload` consumes comment markers emitted by `nvptx_record_offload_symbol` to build offload mapping tables; comments identify function/variable maps and dimension metadata.
- `offload.h` complements this backend by defining the accelerator device id used by `acc_on_device`.
- PTX runtime conventions such as `__nvptx_stacks`, `__nvptx_uni`, `gomp_nvptx_main`, and `__reduction_lock` are assumed by generated code and emitted declarations.
- The backend relies on attributes added by OpenACC/OpenMP lowering, for example `oacc function`, `omp target entrypoint`, `omp target device_ancestor_nohost`, `omp declare target indirect`, and custom `oacc gang-private`.

## Risks
- This file contains several explicit PTX JIT workarounds (`WORKAROUND_PTXJIT_BUG*`, `prevent_branch_around_nothing`, `workaround_barsyncs`, `workaround_uninit_*`), which signals fragile dependence on PTX JIT behavior and higher regression risk when changing late RTL or emitted control flow.
- The backend skips normal register allocation (`TARGET_NO_REGISTER_ALLOCATION true`) and depends on custom pseudo declaration logic plus `nvptx_reorg`; changes elsewhere in GCC that assume reload/RA may break NVPTX silently.
- OpenACC dimension logic and SIMT neutering rely on many invariants: worker implies vector partitioning, vector lengths must be warp multiples, and per-worker barriers are bounded. Violating these assumptions could produce invalid or deadlocking kernels.
- Reduction lowering mixes lockless CAS loops, explicit CFG surgery, and lock-based fallbacks. That makes correctness sensitive to type sizes, volatility, barrier placement, and dominator/loop updates.
- File-end deferred declaration emission means missing symbol recording can surface only after full unit output, which complicates debugging.

## Test/build signals
- The file has no self-contained tests or build recipes; its correctness is inferred from GCC target compilation and offload tests.
- Internal evidence of expected validation behavior includes multiple `gcc_assert`, `gcc_checking_assert`, `gcc_unreachable`, warnings for rewritten dimensions, and hard errors for unsupported option combinations or impossible PTX version/SM combinations.
- Presence of compatibility code for OpenACC, OpenMP, libgcc mode support, and PTX aliases suggests it is exercised by GCC tests for offloading, ABI lowering, builtin expansion, and assembler emission rather than by a standalone build target.
