# Research: sources/gcc/gcc/rust/expand/rust-proc-macro.h

## Purpose
This header declares the small wrapper types and loader entry points that expose procedural macros to the rest of gccrs.

## Important APIs/Data Structures
`BangProcMacro`, `AttributeProcMacro`, and `CustomDeriveProcMacro` each store a user-visible name, a generated `NodeId`, and the foreign proc-macro function handle. Accessors provide the name, node ID, and callable bridge handle. The free functions `load_macros` and `generate_proc_macro_decls_symbol` form the public loading API.

## Control Flow
The intended flow is simple: load a library with `load_macros`, wrap discovered bridge records in one of the proc-macro wrapper classes, register them in compiler mappings, then invoke the stored handle during macro expansion.

## Dependencies
The header includes the libproc_macro bridge declarations and common mapping/node-ID support from `rust-mapping-common.h`.

## Integration Points
`MacroExpander` and name-resolution/mapping code use these wrappers to distinguish bang macros, attribute macros, and custom derive macros while still sharing the same bridge infrastructure.

## Risks
The wrappers are thin and depend on the bridge ABI staying stable. `CustomDeriveProcMacro` also copies an attribute array from the bridge struct, so incorrect bridge metadata would propagate directly into derive registration.

## Test/Build Signals
The most relevant signals are successful registration of each proc-macro kind and correct symbol-name generation for exported declaration arrays. The wrapper API itself is straightforward and mostly validated through integration tests.
