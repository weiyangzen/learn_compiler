# Research: sources/gcc/include/gcc-interface.h

## Purpose
This header defines the generic, language-independent base interface shared by GCC front-end adapters exposed to tools like GDB. It establishes the common object model, versioning, and compilation-control operations that language-specific interfaces build on.

## Important APIs/data structures
The core opaque identifiers are `gcc_type`, `gcc_decl`, and `gcc_address`, all represented as `unsigned long long`. The main ABI objects are `struct gcc_base_context` and `struct gcc_base_vtable`. `enum gcc_base_api_version` defines versions 0 and 1, where v1 supersedes deprecated `set_arguments_v0` and `compile_v0` with `set_arguments`, `set_triplet_regexp`, `set_driver_filename`, `set_verbose`, and `compile`. The base vtable also includes `set_source_file`, `set_print_callback`, and `destroy`. `struct gcc_type_array` is a shared container for argument-type lists when constructing function types. The macro `GCC_FE_WRAPPER_FUNCTION` publishes the internal wrapper function name used by GDB-generated code.

## Control flow
A client acquires a language-specific context whose first field is this base context, negotiates interface version through the vtable's `version`, configures the source file, output verbosity, print callback, and compiler selection, sets arguments, and finally requests a compilation. The design explicitly supports one-shot argument setup per compilation rather than persistent argument reuse.

## Dependencies
The header is intentionally minimal and must compile as both C and C++. It expects language-specific interfaces to embed `gcc_base_context` and provide compatible vtables extending the base contract.

## Integration points
This is the shared ABI foundation for `gcc-c-interface.h` and `gcc-cp-interface.h`. It also bridges debugger-side code to actual compiler-driver invocation through either a triplet regexp or explicit driver filename, and it surfaces text diagnostics back to the client through `set_print_callback`.

## Risks
The use of integer-like opaque handles means type safety is intentionally weak across the ABI boundary. The vtable is append-only and versioned, so clients must check `version` before using newer methods. Another subtle risk is lifecycle management: strings passed into setters are copied by GCC in some cases but not all associated resources are described here, so caller assumptions must follow the documented per-method ownership rules.

## Test/build signals
The header contains explicit deprecation and version-evolution notes, which is a clear ABI-stability signal. Useful validation includes version negotiation tests, compile-path tests using both triplet regexp and driver filename selection, callback wiring for printed diagnostics, and checks that language-specific contexts embed and expose the base vtable correctly.
