# Research: sources/gcc/gcc/target-globals.cc

## Purpose

`target-globals.cc` implements save/restore support for GCC's switchable target state. It materializes a `target_globals` snapshot object, populates it with either static defaults or freshly allocated target-specific substructures, and restores global pointers so backend code can swap target contexts safely.

## Important APIs/data structures

- `default_target_globals`, a statically initialized `target_globals` instance whose fields point at the process-wide default target state objects.
- `target_globals`, defined in the paired header, aggregating pointers to target-owned subsystems such as registers, RTL state, optabs, IRA state, builtins, reload, and ABI info.
- `save_target_globals()`, which allocates a new snapshot, allocates each target subobject, calls `restore_target_globals(g)`, then reinitializes dependent state with `init_reg_sets()` and `target_reinit()`.
- `save_target_globals_default_opts()`, which temporarily swaps optimization nodes so the saved optabs state reflects default optimization settings rather than function-specific `optimize` attributes.
- `target_globals::~target_globals()`, which destroys and frees dynamically allocated substructures for non-default snapshots.

## Control flow

All logic is compiled only when `SWITCHABLE_TARGET` is enabled. `save_target_globals()` allocates a `target_globals` object, allocates each contained state object using either GC-managed allocation (`ggc_cleared_alloc`) or normal heap helpers (`XCNEW`), installs the snapshot via `restore_target_globals`, then rebuilds derived target state with `init_reg_sets()` and `target_reinit()`. `save_target_globals_default_opts()` wraps that flow with temporary changes to `optimization_current_node` and `global_options`, ensuring `this_target_optabs` is captured under default optimization settings. Destruction frees only dynamically allocated snapshots and skips the static `default_target_globals`.

## Dependencies

- Depends directly on many backend headers and subsystems: `backend.h`, `rtl.h`, `tree.h`, `expmed.h`, `optabs-query.h`, `regs.h`, `ira.h`, `reload.h`, `libfuncs.h`, `cfgloop.h`, `builtins.h`, `gcse.h`, `bb-reorder.h`, `lower-subreg.h`, `function-abi.h`, and `tm_p.h`.
- Allocation uses GCC memory helpers `ggc_cleared_alloc`, `XCNEW`, and `XDELETE`.
- Optimization-state handling depends on `optimization_current_node`, `optimization_default_node`, `TREE_OPTIMIZATION`, and `cl_optimization_restore`.

## Integration points

- Called by code paths that need to switch between target variants within one compiler process, such as multilib or attribute-driven target changes.
- Reconnects global `this_target_*` pointers used throughout backend code, so the snapshot API is a low-level integration layer for many otherwise unrelated passes.
- Coordinates with register-set initialization and target reinitialization to keep derived caches consistent after a restore.

## Risks

- The object owns a mix of GC-managed and manually managed allocations; incorrect lifetime assumptions could lead to leaks, double frees, or stale pointers.
- `save_target_globals_default_opts()` mutates process-global optimization state temporarily, so misuse or unexpected reentrancy would be hazardous.
- New target substructures must be added consistently in the constructor path, restore path, and destructor; omissions would create partially switched targets.
- Because many backend subsystems read `this_target_*` globals directly, any missed reinitialization step can leave cross-target cached state inconsistent.

## Test/build signals

- This file is only exercised in builds where `SWITCHABLE_TARGET` is true; non-switchable builds compile out the implementation entirely.
- Successful compilation requires consistent declarations across many backend state types and macros, making it sensitive to target-global schema drift.
- Runtime coverage should include switching target contexts with and without non-default optimization attributes to exercise both save entry points.
