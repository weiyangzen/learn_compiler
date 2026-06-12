# Research: sources/gcc/gcc/config/arm/arm-protos.h

## Purpose
This header is the exported prototype surface for the ARM backend. It gathers declarations for code-generation helpers, builtin handling, target legality checks, pass construction, and language-visible target hooks so that multiple ARM backend translation units can share a single declaration contract.

## Important APIs/Data Structures
- Pass integration:
  - `rtl_opt_pass *make_pass_insert_bti (gcc::context *ctxt);`
- General builtin hooks:
  - `arm_expand_builtin`
  - `arm_builtin_decl`
  - `arm_init_builtins`
  - `arm_check_builtin_call`
- MVE-specific public namespace:
  - `arm_mve::handle_arm_mve_types_h`
  - `arm_mve::handle_arm_mve_h`
  - `arm_mve::builtin_decl`
  - `arm_mve::resolve_overloaded_builtin`
  - `arm_mve::check_builtin_call`
  - `arm_mve::gimple_fold_builtin`
  - `arm_mve::expand_builtin`
- Memory/vector helpers relevant to MVE and NEON:
  - `mve_bool_vec_to_const`
  - `mve_vector_mem_operand`
  - `mve_struct_mem_operand`
  - NEON immediate and vector construction helpers
- Large conditional declaration blocks under `#ifdef RTX_CODE` and `#if defined TREE_CODE`, which segment the API by the including compilation context.

## Control Flow
- The file itself has no runtime control flow.
- It shapes control flow indirectly by defining which target hooks and helpers other files may call:
  - frontend builtin dispatch reaches ARM builtin handlers through declarations here
  - pass-pipeline construction reaches `make_pass_insert_bti`
  - RTL and legality code paths call the many `arm_*`, `neon_*`, and `mve_*` helpers declared here
- The `arm_mve` namespace block is the most direct bridge from generic ARM builtin dispatch into the dedicated MVE builtin implementation file.

## Dependencies
- Includes `sbitmap.h` and `tree.h`.
- Relies on many GCC internal types being visible at inclusion sites, such as `rtx`, `machine_mode`, `gcall`, `location_t`, `CUMULATIVE_ARGS`, and target-specific enums.
- Cross-references implementation files mentioned in the header comment, especially `arm.cc` and `pe.c`, but also the MVE builtin implementation unit.

## Integration Points
- Central handshake point between ARM backend modules, the GCC middle end, and the frontend builtin machinery.
- Exposes the constructor for the BTI pass, tying pass registration to implementation.
- Exposes both generic ARM builtin hooks and the specialized MVE builtin sub-hooks, which lets the ARM backend multiplex different builtin families.
- The declarations for MVE and NEON memory/vector helpers show that MVE lowering reuses some shared ARM/NEON backend infrastructure rather than existing in isolation.

## Risks
- Declaration drift is the dominant risk. Because this file is broad, stale signatures can produce subtle compile errors or ABI mismatches across backend translation units.
- The `#ifdef RTX_CODE` and `TREE_CODE` partitions are easy to break if a declaration is moved into the wrong conditional block.
- The file mixes generic ARM, NEON, MVE, TLS, stack-protection, and pass-construction APIs, so edits can have wider blast radius than the local area might suggest.
- The exposed MVE hooks are part of the target builtin contract; changing them impacts overload resolution, checking, folding, or expansion dispatch elsewhere.

## Test/Build Signals
- Header guard `GCC_ARM_PROTOS_H` protects inclusion.
- A large fraction of build breakages after backend refactors would surface here first as missing or mismatched declarations.
- The dedicated `arm_mve` namespace section is a useful audit point: if MVE functionality is added or removed, this block should normally change in sync with the implementation.
