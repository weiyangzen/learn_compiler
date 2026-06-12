# Research: sources/gcc/gcc/d/modules.cc

## Purpose
`modules.cc` emits D `ModuleInfo` metadata, aggregates module constructors/destructors/unittest hooks, registers per-object module references in the `minfo` linker section, and finalizes deferred declarations at the end of D compilation. It is the main integration point between the D frontend's notion of a module and druntime's startup/teardown protocol.

## Important APIs/data structures
- `struct module_info`: in-memory accumulator of constructor/destructor/unit-test declarations and associated gate variables while compiling one module.
- `enum module_info_flags`: bit layout that must match druntime's `object_.d` ABI for `ModuleInfo` optional fields.
- Global state: `current_moduleinfo`, `current_testing_module`, `current_module_decl`, and `deferred_inline_declarations`.
- `get_internal_fn` and `build_internal_fn`: synthesize internal helper functions used for aggregated ctor/dtor/test dispatch and DSO registration.
- `build_funcs_gates_fn`: creates a function that first increments gate variables and then calls a sequence of functions.
- `get_moduleinfo_type`, `get_moduleinfo_decl`: build/cache the base `ModuleInfo` record type and the VAR_DECL for a concrete module.
- DSO registration helpers `get_compiler_dso_type`, `get_dso_registry_fn`, `build_dso_cdtor_fn`, `build_dso_registry_var`, and `register_moduleinfo`.
- Layout helpers `layout_moduleinfo_field`, `layout_moduleinfo_fields`, and `layout_moduleinfo`.
- Entry points `build_module_tree`, `register_module_decl`, `d_defer_declaration`, `d_module_context`, and `d_finish_compilation`.

## Control flow
`build_module_tree` is the top-level driver. It asserts that only one module is being lowered at a time, initializes `module_info` accumulators, exposes them through globals, then walks `decl->members` via `build_decl_tree`. During that walk, `register_module_decl` is called for declarations of interest and pushes static ctors, dtors, shared ctors/dtors, standalone shared ctors, and unittests into the active accumulator. Destructor gate variables are collected so the synthetic wrapper can bump them before invoking the destructor chain.

After member emission, `build_module_tree` optionally creates a separate synthetic testing module when `-fbuilding-libphobos-tests` is active. It builds wrapper functions such as `__modtestctor` or `__modtestsharedctor` with `build_funcs_gates_fn`, then emits a dedicated `ModuleInfo` for the mock module so unit tests can coexist with the library without duplicate runtime `ModuleInfo` identities.

For normal output, if module info is enabled and `Module::moduleinfo` exists, the same aggregation step produces wrapper functions for each populated category and then calls `layout_moduleinfo`. `layout_moduleinfo` computes the flag bits, derives the variable-sized record type with `layout_moduleinfo_fields`, constructs the initializer in exact ABI order, finalizes the symbol, and calls `register_moduleinfo`.

`register_moduleinfo` places a `__moduleRef` pointer in the named `minfo` section and, for the first D module in the object file, also emits hidden `dso_slot`, `dso_initialized`, and one constructor/destructor pair. `build_dso_cdtor_fn` synthesizes those functions as guarded calls into `_d_dso_registry` with a locally initialized `CompilerDSOData` record referencing the `__start_minfo`/`__stop_minfo` range.

At the end of compilation, `d_finish_compilation` completes same-body aliases, emits debug info for type decls, and feeds all global declarations through `wrapup_global_declarations`.

## Dependencies
- D frontend AST classes from `dmd/declaration.h`, `dmd/identifier.h`, and `dmd/module.h`.
- GCC tree/symtab/layout hooks from `tree.h`, `cgraph.h`, `stor-layout.h`, `debug.h`, and `toplev.h`.
- Target hooks via `target.h`, `common/common-target.h`, and `d-target.h` for section names and support checks.
- D backend helpers from `d-tree.h` for symbol creation, expression construction, and declaration finalization.
- TypeInfo helpers indirectly through calls such as `get_classinfo_decl` when encoding local classes.

## Integration points
- Druntime ABI: `module_info_flags`, `ModuleInfo` field order, `CompilerDSOData`, `_d_dso_registry`, and named linker section semantics must all match the runtime.
- Module member lowering: `build_decl_tree` and `register_module_decl` cooperate to collect side tables while ordinary declarations are emitted.
- Linker/target integration: `targetdm.d_minfo_section`, `targetdm.d_minfo_section_start`, and `targetdm.d_minfo_section_end` determine whether module registration is supported on the target.
- End-of-compilation integration: `d_finish_compilation` bridges D frontend output into GCC global wrapup and debug emission.

## Risks
- This file keeps mutable singleton-like state (`current_moduleinfo`, `current_module_decl`) and assumes strictly serial module lowering.
- ABI coupling is explicit and brittle: field order, flags, and section behavior must match druntime and linker conventions exactly.
- The first-module-only DSO ctor/dtor emission assumes object-file granularity is the right registration unit; build-system or LTO changes could stress that assumption.
- `layout_moduleinfo_fields` packs optional trailing fields manually, so mistakes in offsets, lengths, or alignment become runtime metadata corruption rather than compile-time errors.
- Test-only module synthesis rewrites unittest ownership; any mismatch there can cause duplicate or missing test registration.

## Test/build signals
- D programs using `static this`, `static ~this`, `shared static this`, `unittest`, local classes, or module imports exercise this file.
- Shared-library and plugin-style builds are especially important because they validate `_d_dso_registry` and named `minfo` section handling.
- Failures appear as missing module initialization, destructor ordering bugs, duplicate `ModuleInfo` conflicts, or runtime startup/teardown issues rather than parser errors.
- Target support issues surface early through `sorry("-fmoduleinfo is not supported on this target")` or broken linker symbols for the section boundaries.
