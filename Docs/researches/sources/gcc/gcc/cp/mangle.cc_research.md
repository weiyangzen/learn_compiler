# Research: sources/gcc/gcc/cp/mangle.cc

## Purpose
`mangle.cc` implements GCC's C++ name mangling under the IA-64 C++ ABI, plus GCC-specific extensions for modules, constraints, reflection-like constructs, thunks, TLS helpers, guard variables, decomposition bindings, and ABI-compatibility warnings. It converts decls, types, expressions, and special runtime artifacts into linker-visible mangled names and also keeps compatibility machinery for past ABI versions.

## Important APIs and Data Structures
- Global mangling state `globals G`: tracks current substitutions, current entity, parameter-depth nesting, ABI-warning flags, and whether module mangling was used.
- `name_obstack`, `mangle_obstack`, `name_base`: shared mutable storage for incremental mangled-name construction. The file is explicitly non-reentrant.
- Initialization/lifecycle: `init_mangle()`, `start_mangling()`, `finish_mangling()`, `finish_mangling_get_identifier()`.
- Core entry points: `mangle_decl()`, `mangle_type_string()`, `mangle_typeinfo_for_type()`, `mangle_typeinfo_string_for_type()`, `mangle_vtbl_for_type()`, `mangle_vtt_for_type()`, `mangle_ctor_vtbl_for_type()`, `mangle_thunk()`, `mangle_guard_variable()`, `mangle_tls_init_fn()`, `mangle_tls_wrapper_fn()`, `mangle_ref_init_variable()`, `mangle_template_parm_object()`, `mangle_module_global_init()`, `mangle_decomp()`.
- Writer layer: `write_mangled_name`, `write_encoding`, `write_name`, `write_type`, `write_expression`, `write_template_args`, `write_substitution`, `write_module`, plus many specialized helpers for ABI productions.
- Substitution machinery: `canonicalize_for_substitution()`, `add_substitution()`, `find_substitution()`, `subst_identifiers[]`.
- ABI guardrails: `mangle_return_type_p()`, `maybe_check_abi_tags()`, `abi_warn_or_compat_version_crosses()` helpers.

## Control Flow
- Public mangling APIs all start with `start_mangling(entity)`, which clears `G`, resets the obstack arena, and establishes the current entity context.
- Name construction then proceeds through writer functions. For normal decls, `mangle_decl()` first filters out dependent/uninstantiated cases, computes or preserves special anonymous-type names, calls `get_mangled_id()`, and stores the resulting assembler name on the decl.
- `get_mangled_id()` delegates to `mangle_decl_string()`, which writes either a type mangling (`TYPE_DECL`) or a top-level encoded name and then hands the result to `targetm.mangle_decl_assembler_name()`.
- `write_mangled_name()` handles the ABI top-level form. It emits unmangled extern `"C"` names when permitted, otherwise prefixes `_Z` and delegates to `write_encoding()`. Coroutine helper suffixes are appended after the main encoding.
- `write_encoding()` emits the scoped name and, for functions, the bare function type and possibly trailing requirements constraints. That path fans into the large family of `write_*` helpers for names, types, expressions, template parameters, lambdas, reflection nodes, arrays, pointers-to-members, and constraints.
- Module-aware mangling flows through `maybe_write_module()`, `write_module()`, `mangle_module_component()`, and `mangle_module_substitution()`, sharing the substitution number space with entity substitutions but using `NULL_TREE` placeholders.
- After the final bytes are emitted, `finish_mangling_internal()` truncates substitution state, calls `mangle_module_fini()` if needed, appends the NUL terminator, and returns either a raw string or an interned identifier.
- ABI-compatibility handling in `mangle_decl()` can re-run mangling under `flag_abi_compat_version` and `warn_abi_version`, emit aliases, and diagnose when spellings differ across ABI versions.

## Dependencies
- GCC front-end/core headers: `cp-tree.h`, `stringpool.h`, `cgraph.h`, `stor-layout.h`, `attribs.h`, `contracts.h`.
- Target hooks and ABI-adjacent subsystems: `target.h`, `vtable-verify.h`.
- GCC tree/query helpers for concepts, templates, modules, lambdas, thunks, structured bindings, and reflection-like nodes.
- ABI/module helpers external to this file: `mangle_module()`, `mangle_module_fini()`, `get_originating_module()`, `check_abi_tags()`, `record_mangling()`, `note_mangling_alias()`.
- Memory/GC infrastructure: obstacks, GC vectors, `GTY` annotations.

## Integration Points
- Every part of the C++ front end that needs assembler names for decls or runtime metadata depends on this file's public entry points.
- The file integrates tightly with target hooks via `targetm.mangle_decl_assembler_name()` so final symbol spelling can incorporate target-specific adjustments.
- Template, constraints, modules, coroutines, TLS, and exception-spec semantics all feed mangling shape here, making this file a convergence point for many language features.
- ABI-tag checking and compatibility warnings integrate with diagnostics and alias-emission logic used during code generation and LTO.
- `decl_tls_wrapper_p()` provides a reverse integration point, letting other code recognize names generated by this module.

## Risks
- The implementation is intentionally non-reentrant because it uses process-global mutable state and shared obstacks. Any future parallel or nested mangling usage would require structural redesign.
- ABI compatibility is subtle. Small changes in helper behavior can silently alter external symbol names, ODR matching, or compatibility aliases.
- Module substitutions share numbering with entity substitutions but use null sentinels; this is compact but easy to misuse during refactors.
- The file contains a very large surface area of specialized `write_*` logic. Feature additions in templates, constraints, or reflection-like trees can miss required mangling hooks.
- Some paths intentionally remangle under alternate ABI versions to compare results; careless recursion or cached state leakage would produce hard-to-diagnose warnings or wrong aliases.

## Test/Build Signals
- No local test harness is embedded, but this file is strongly exercised by GCC C++ ABI, mangling, modules, concepts, coroutine, and TLS regression suites.
- Checking builds help catch substitution-table invariants and unexpected tree shapes via many `gcc_assert` / `gcc_checking_assert` sites.
- ABI regressions are externally visible: changed assembler names, new warnings under `-Wabi`, or missing compatibility aliases are high-signal failures.
- `init_mangle()` and the end-of-file APIs form clear build hooks; if surrounding generated headers or tree codes change incompatibly, this file tends to fail at compile time.
