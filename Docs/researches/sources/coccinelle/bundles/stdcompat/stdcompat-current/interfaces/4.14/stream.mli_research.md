# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.14/stream.mli

## Purpose
Defines the legacy lazy stream abstraction and parser-oriented operations built around demand-driven token production. This `stream` interface is the OCaml `4.14` snapshot carried under `stdcompat-current/interfaces` so downstream code can type-check against a stable signature while tracking upstream standard-library evolution.

## Important APIs/Data Structures
- Key types: `t`.
- Module and functor surface: none exposed at the signature level.
- Representative values/functions: `from`, `of_list`, `of_string`, `of_bytes`, `of_channel`, `iter`, `next`, `empty`, `peek`, `junk`, `count`, `npeek`.
- Low-level externals: none exposed at the signature level.
- Exceptions and error signals: `Failure`, `Error`.

## Control Flow
The control flow revolves around mutable parser state: create or receive a buffer/engine state, advance through input symbols, consult positions or stack information, and surface errors at the point parsing can no longer continue.

## Dependencies
- Explicit module references in the signature: none exposed at the signature level.
- Runtime/compiler primitive bindings: none exposed at the signature level.
- Packaging context: the file lives in the versioned stdcompat interface tree for OCaml `4.14`, so any consumer depends on this path matching the corresponding upstream compiler release.

## Integration Points
It plugs into generated or handwritten lexical/parsing pipelines where token buffers, parser stacks, and position tracking must compose cleanly. In stdcompat terms, this file is an API contract that other compatibility modules can re-export or adapt without depending directly on one compiler-version-specific standard library.

## Risks
- Because this is an interface-only file, semantic guarantees come from matching the upstream implementation; signature drift or missing declarations would break the compatibility contract during compilation.
- Legacy stream parsing APIs are stateful and historically error-prone; they are also a likely compatibility hotspot because newer code prefers Seq/lexbuf patterns.
- The exposed surface includes stateful or low-level behavior that is hard to validate by type checking alone; runtime tests need to cover exceptional paths and resource/liveness concerns.

## Test/Build Signals
- Signature inventory from this file: `1` type declarations, `0` module types, `0` modules/functors, `21` `val` items, `0` `external` bindings, `2` exceptions.
- Build signal: this reportable surface is useful only if code compiled against OCaml `4.14` can resolve the same names, arities, labels, and abstract/public type boundaries shown here.
- Test signal: downstream compatibility checks should verify representative creation/use/error flows for the exported API categories and ensure no declarations disappear or change labels between supported compiler versions.
