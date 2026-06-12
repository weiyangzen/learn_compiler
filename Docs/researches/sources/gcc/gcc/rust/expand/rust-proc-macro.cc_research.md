# Research: sources/gcc/gcc/rust/expand/rust-proc-macro.cc

## Purpose
This file loads procedural macro shared libraries, registers bridge callbacks used by libproc_macro internals, and wraps the discovered macro entry points in gccrs-specific handle objects.

## Important APIs/Data Structures
`BangProcMacro`, `AttributeProcMacro`, and `CustomDeriveProcMacro` constructors assign a fresh gccrs `NodeId` and retain the foreign function pointer. `literal_from_string` and `tokenstream_from_string` provide bridge callbacks that parse textual data back into proc-macro bridge literals and token streams. `register_callback` writes callback pointers into symbols exported by the proc-macro library. `load_macros_array`, `load_macros`, and `generate_proc_macro_decls_symbol` implement dynamic loading and symbol resolution.

## Control Flow
The loader opens the shared object with `LoadLibraryA` or `dlopen`, registers string-to-token/literal callbacks plus availability state, computes the exported proc-macro declarations symbol, and reinterprets that symbol as a `ProcMacro::ProcmacroArray`. `load_macros` then converts the returned array into a C++ vector. Conversion callbacks rely on gccrs lexer/token-converter infrastructure so the bridge uses native token semantics.

## Dependencies
The file depends on diagnostics, session line maps, the lexer, token conversion, attribute support, and platform dynamic-loading headers. It also uses `Analysis::Mappings` indirectly for proc-macro wrapper node IDs.

## Integration Points
This is the runtime boundary between gccrs and compiled proc-macro crates. `MacroExpander` uses the loaded handles later through mapping lookups, and the bridge callbacks let the proc-macro side construct tokens and literals understood by gccrs.

## Risks
The loader intentionally leaks dynamic-library handles because unloading is unsupported. Stable-crate-id handling is still a FIXME, so incompatible versions could theoretically be loaded under the same symbol scheme. Errors are reported only when expected registration symbols are missing or library loading fails, and wrong bridge signatures would be severe enough to corrupt runtime behavior.

## Test/Build Signals
Two `static_assert`s verify callback signatures against proc-macro bridge typedefs at compile time. Runtime coverage should include valid proc-macro loading, missing-symbol failures, token-stream round trips, and cross-platform shared-library behavior.
