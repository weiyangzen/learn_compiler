# Research: sources/gcc/gcc/rust/lang-specs.h

## Purpose
This file contributes Rust-specific driver specs to GCC’s `default_compilers` table. Its job is to tell the GCC driver how `.rs` inputs map to the Rust frontend and which command template to invoke for compilation.

## Important APIs/data structures
- The file is not a normal C++ header API; it is a table fragment consumed by `gcc.cc`.
- The first entry maps the `.rs` extension to the synthetic compiler key `@rust`.
- The second entry maps `@rust` to the driver spec string:
  `crab1 %i %(cc1_options) %{I*} %{L*} %D %{!fsyntax-only:%(invoke_as)}`

## Control flow
- GCC driver dispatch sees a file with `.rs`, resolves it to `@rust`, and then expands the associated spec string.
- The spec launches `crab1` as the Rust frontend executable, forwards common cc1 options plus include/library search flags, preserves `%D`, and only invokes the assembler when `-fsyntax-only` is not set.

## Dependencies
- Depends on GCC driver infrastructure rather than Rust frontend classes.
- Uses GCC spec-string syntax and the existence of the `crab1` frontend binary plus standard driver substitutions such as `%(cc1_options)` and `%(invoke_as)`.

## Integration points
- This is the bridge between the user-facing `gcc`/`g++` style driver and the Rust frontend implementation.
- Search path options `-I` and `-L` forwarded here feed later stages such as import lookup in the Rust frontend metadata/import subsystem.
- The choice to skip assembler invocation under `-fsyntax-only` affects end-to-end build orchestration and testing behavior.

## Risks
- The file is tiny but high leverage: an incorrect spec string would make all Rust driver invocations fail or skip required stages.
- The command hardcodes `crab1`, so renames or packaging mismatches would break driver integration.
- Because it is table-fragment syntax, ordinary header tooling can misread it; mistakes may only appear when GCC compiles its driver tables.

## Test/build signals
- Build-time integration is validated when GCC compiles `gcc.cc` with this fragment included.
- Runtime signals are driver-level: compiling a `.rs` file should route through `crab1`, propagate `-I`/`-L`, and honor `-fsyntax-only` by not assembling.
