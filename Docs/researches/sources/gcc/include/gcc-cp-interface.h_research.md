# Research: sources/gcc/include/gcc-cp-interface.h

## Purpose
This header defines the public C/C++-compatible interface to GCC's C++ front end for external consumers such as GDB. It extends the base GCC interface with versioning, callback hooks, opaque handles for template and expression objects, and a large vtable of C++-specific construction operations.

## Important APIs/data structures
The key public types are `struct gcc_cp_context` and `struct gcc_cp_fe_vtable`. Supporting opaque handles include `gcc_utempl` for unbound class templates and `gcc_expr` for expressions. Template and function-argument container structs are `gcc_cp_template_args` and `gcc_cp_function_args`; base-class lists use `struct gcc_vbase_array`. Important enums include `gcc_cp_api_version`, `gcc_cp_qualifiers`, `gcc_cp_ref_qualifiers`, `gcc_cp_template_arg_kind`, `gcc_cp_symbol_kind`, and `gcc_cp_oracle_request`. `gcc_cp_symbol_kind` doubles as a flag space for access bits and many semantic modifiers: virtual/pure/final/defaulted/deleted/special functions, constexpr/thread-local variables, mutable fields, scoped enums, struct-vs-class, and virtual base-class markers. Callback typedefs cover symbol lookup, symbol-address lookup, and enter/leave user-expression scope notifications.

## Control flow
A client obtains a `gcc_cp_context`, registers callbacks with `set_callbacks`, and then drives GCC through the `cp_ops` vtable populated from `gcc-cp-fe.def`. Name lookup can lazily call back into the client while parsing. Scope-entry callbacks let the client synchronize debugger-visible locals with GCC's user-expression evaluation scope.

## Dependencies
It depends on `gcc-interface.h` for the base context and shared opaque identifiers, and on `gcc-cp-fe.def` for the method list. It also depends on exact agreement between the bit-packed flag conventions in `gcc_cp_symbol_kind` and the compiler-side implementation.

## Integration points
This is the principal contract for debugger-side C++ expression support. It exposes enough surface to reconstruct namespace contents, local scopes, templates, overloaded operators, class definitions, and lambda closures inside GCC while the debugger answers lookup callbacks.

## Risks
The combined enum-and-flag design is compact but easy to misuse: callers must combine base symbol kinds with only the flag subsets valid for that kind. The API is also callback-heavy and stateful, so version mismatches or incorrect scope sequencing can cause subtle failures. Because `GCC_CP_FE_LIBCC` and `GCC_CP_FE_CONTEXT` are part of the dynamic-loading contract, implementation/export drift would surface at runtime rather than compile time.

## Test/build signals
Versioning is simpler here than the C FE (`GCC_CP_FE_VERSION_0` only), but the interface is much richer semantically. Build validation should cover C and C++ inclusion, shared-library symbol lookup, callback registration, and representative use of each major flag family. Runtime tests should especially exercise scope-entry callbacks, template argument containers, and mixed symbol-kind/flag combinations.
