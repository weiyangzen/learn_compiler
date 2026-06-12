# Research: sources/gcc/gcc/m2/gm2-gcc/init.cc

## Purpose
`init.cc` orchestrates front-end runtime/module initialization for GNU Modula-2. It splits startup into one-time global initialization and per-compilation initialization, then dispatches into `M2Comp_compile`.

## Important APIs/Data Structures
- Exported entry points: `init_FrontEndInit` and `init_PerCompilationInit`.
- The file is mostly a large list of `extern "C"` module init functions such as `_M2_Debug_init`, `_M2_SymbolTable_init`, `_M2_PCSymBuild_init`, and `_M2_M2GenGCC_init`.
- No complex local data structures are defined; ordering is the important state.

## Control Flow
`init_FrontEndInit` performs one-time setup of foundational runtime and environment modules: debug/error runtime, strings, I/O, storage, paths, search logic, and options. `init_PerCompilationInit` then initializes compilation-scoped semantic/codegen modules such as indexing, name tables, symbol tables, passes, quads, builtins-related support, and diagnostics before calling `M2Comp_compile(filename)`. The control flow is strictly linear and order-dependent.

## Dependencies
- Includes `init.h`, `config.h`, and `system.h`.
- Depends on a long list of generated or runtime init symbols exposed by GM2 modules.
- Uses C linkage so C++ compilation can call Modula-2 generated runtime entry points.

## Integration Points
- This is the top-level bridge from GCC driver/front-end code into the Modula-2 compilation pipeline.
- The ordering embeds assumptions about which runtime modules must exist before options, symbol tables, passes, or code generation are used.

## Risks
- Initialization order is hard-coded and long, so reordering or missing a module can create subtle startup failures.
- The file does not guard against repeated global initialization or partial per-compilation initialization.
- Since `init_PerCompilationInit` ends by invoking compilation directly, it mixes setup and execution rather than returning a configured context.

## Test/Build Signals
- Strong build signal: all referenced `_M2_*_init` symbols must link successfully.
- Strong runtime signal: end-to-end compile tests will fail early if ordering is wrong.
- No local assertions validate module ordering, so integration tests are the primary safety net.
