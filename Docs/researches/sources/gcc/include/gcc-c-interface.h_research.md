# Research: sources/gcc/include/gcc-c-interface.h

## Purpose
This header defines the C-specific extension of the generic GCC/GDB interface. It gives a debugger-side client a versioned, C-compatible vtable for creating C declarations and types inside GCC and for answering name/address lookup requests during parsing.

## Important APIs/data structures
It builds on `gcc-interface.h` and introduces `struct gcc_c_context`, `struct gcc_c_fe_vtable`, and version enum `gcc_c_api_version` with versions 0, 1, and 2. Supporting enums include `gcc_qualifiers`, `gcc_c_symbol_kind`, and `gcc_c_oracle_request`. Callback typedefs `gcc_c_oracle_function` and `gcc_c_symbol_address_function` let GCC ask the client to materialize or locate symbols lazily. The vtable starts with `c_version`, provides `set_callbacks`, and then includes the method suite from `gcc-c-fe.def`. It also publishes dynamic-loading identifiers `GCC_C_FE_LIBCC` and `GCC_C_FE_CONTEXT` and the initialization function type `gcc_c_fe_context_function`.

## Control flow
A client first obtains a `gcc_c_context` from the exported initialization function, then configures callbacks so GCC can resolve missing symbols during parsing. After that, the client uses the vtable methods to build types, declarations, enums, records, and bindings as needed. Version comments show the interface is additive: v1 added `char_type` and builtin-aware numeric type builders; v2 added `finish_record_with_alignment`.

## Dependencies
The header depends on the generic types and base context from `gcc-interface.h`, on the method manifest `gcc-c-fe.def`, and on exact C/C++ shared-header compatibility. Implementations must provide the vtable and exported context-construction symbol from `libcc1.so`.

## Integration points
This is the contract between GDB's C-expression support and GCC's libcc1 front end. The oracle callbacks are the key integration hook: they let the parser request identifiers, tags, labels, and builtin addresses on demand rather than requiring all symbols to be predeclared.

## Risks
The design is ABI-sensitive because the vtable layout is public and versioned. The context stores both base and C-specific vtable pointers, so mismatched initialization or version negotiation can fail subtly. Another risk is callback reentrancy and sequencing: lookup callbacks are expected to use the same API to populate GCC state while parsing is in progress.

## Test/build signals
Version enums, dynamic-loading symbol names, and dual C/C++ compatibility are strong build signals. Validation should cover successful loading of `libcc1.so`, version negotiation, callback-driven symbol resolution, and construction of representative C entities including aligned records and builtin-named primitive types.
