# Research: sources/gcc/gcc/d/d-builtins.cc

## Purpose
This file is the D frontend's bridge to GCC builtin types, builtin functions, and predefined version identifiers. It converts GCC `tree` types into DMD frontend `Type` objects, materializes the synthetic `gcc.builtins` module, registers builtin declarations with GCC lang hooks, and supports compile-time evaluation of folded builtin results.

## Important APIs/data structures
- `build_frontend_type(tree type)`: converts GCC backend types into D frontend types, including pointers, references, arrays, vectors, records, and C-style function signatures.
- `d_eval_constant_expression(const Loc&, tree cst)`: converts GCC constants back into D frontend `Expression` nodes for CTFE-compatible builtin evaluation.
- `d_init_versions()`: seeds predefined D version identifiers, including CPU/OS identifiers from `targetdm`.
- `d_build_builtins_module(Module *m)`: constructs the `gcc.builtins` module contents from recorded builtin decls and types.
- `d_maybe_set_builtin(Module *m)` and `maybe_set_builtin_1(Dsymbol *d)`: scan user-declared `extern(C)` declarations and bind them to known GCC library builtins when signatures match closely enough.
- `d_init_builtins()`: initializes builtin type nodes, builtin function tables, target builtins, and common builtin nodes.
- `d_register_builtin_type(tree, const char *)`, `d_builtin_function(tree)`, `d_builtin_function_ext_scope(tree)`: lang-hook entry points used by GCC builtin registration.
- `builtin_data`: caches converted frontend/backend type pairs and optional generated D symbols for reuse while synthesizing `gcc.builtins`.
- Global vectors `gcc_builtins_functions`, `gcc_builtins_types`, and `builtin_converted_decls`: persistent registries of builtin objects collected before module synthesis.

## Control flow
Initialization starts in `d_init_builtins()`, which creates D-specific type nodes, defines builtin signatures using GCC builtin tables, then lets target hooks add target-specific builtins. During semantic processing, `Compiler::onParseModule` in `d-compiler.cc` may call `d_build_builtins_module()` when `gcc.builtins` is imported. That routine walks the recorded builtin decl vectors, converts each backend type through `build_frontend_type()`, wraps functions in D `FuncDeclaration` nodes with inferred purity/trust attributes, adds type aliases, emits target-specific `va_list` aliases, and appends converted record declarations accumulated during type conversion.

Separately, modules that may declare C library builtins are queued by `d_add_builtin_module()` and later scanned by `d_maybe_set_builtin()` after first semantic. `maybe_set_builtin_1()` recursively descends attributes, finds `extern(C)` declarations without bodies, looks up matching GCC builtin decls by identifier, binds `fd->csym`, copies user attributes, optionally overrides the assembler name, and warns on type mismatches via `covariant_with_builtin_type_p()`.

For CTFE, builtin calls folded by GCC are converted back to D expressions by `d_eval_constant_expression()`, which recognizes integer, real, complex, string, vector, and specific address-of-string forms.

## Dependencies
- DMD frontend types and ASTs from `dmd/*` headers, especially `Type`, `Module`, `FuncDeclaration`, `Expression`, `StructDeclaration`, and semantic helpers.
- GCC tree and builtin infrastructure from `tree.h`, `builtins.h`, `fold-const.h`, `stor-layout.h`, `target.h`, and `langhooks.h`.
- D backend glue in `d-tree.h`, `d-frontend.h`, and `d-target.h`.
- Target hooks such as `targetm.init_builtins`, `targetm.enum_va_list_p`, `targetm.unwind_word_mode`, and `targetdm.d_cpu_versions`.

## Integration points
- Called from D language initialization via `d_init()` in `d-lang.cc`.
- Supplies lang hooks `LANG_HOOKS_BUILTIN_FUNCTION`, `LANG_HOOKS_BUILTIN_FUNCTION_EXT_SCOPE`, and `LANG_HOOKS_REGISTER_BUILTIN_TYPE` through `d-lang.cc`.
- Consumed by `d-frontend.cc` and `d-compiler.cc` for builtin classification, builtin CTFE, and `gcc.builtins` module generation.
- Uses `build_lang_decl`, `apply_user_attributes`, `create_tinfo_types`, `target.va_listType`, and `build_ctype` from other D frontend/backend bridge files.

## Risks
- `build_frontend_type()` only supports a subset of backend types cleanly; unsupported cases silently return `NULL`, which can drop builtin exposure.
- Record conversion builds synthetic struct declarations before real modules exist and temporarily parents them to a stub `object` module; incorrect later rebinding would confuse semantic ownership.
- Builtin signature matching intentionally strips many D attributes and uses size-based equivalence for integrals, which can hide ABI or semantic mismatches.
- CTFE conversion only handles a narrow set of constant tree shapes; folded builtins producing more complex trees remain unevaluable in the frontend.
- Vector support depends on target vector compatibility checks and may reinterpret arrays/vectors differently than a user expects.

## Test/build signals
- Central build-time signal: successful D frontend initialization and successful synthesis/import of `gcc.builtins`.
- Semantic warnings from `-Wbuiltin-declaration-mismatch` are emitted here when user `extern(C)` declarations disagree with builtin signatures.
- CTFE of builtin calls depends on `d_eval_constant_expression()` recognizing folded trees; failures surface as inability to constant-fold rather than immediate ICE if callers handle `NULL`.
- Target builtin registration paths rely on `targetm.init_builtins()` and lang hook callbacks being wired correctly during compiler startup.
