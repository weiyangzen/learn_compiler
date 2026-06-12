# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/4.14/printf.mli

## Purpose
Defines the typed formatted-output DSL layered over Format/stdout channels and string/buffer destinations. This `printf` interface is the OCaml `4.14` snapshot carried under `stdcompat-current/interfaces` so downstream code can type-check against a stable signature while tracking upstream standard-library evolution.

## Important APIs/Data Structures
- Key types: none exposed at the signature level.
- Module and functor surface: none exposed at the signature level.
- Representative values/functions: `fprintf`, `printf`, `eprintf`, `sprintf`, `bprintf`, `ifprintf`, `ibprintf`, `kfprintf`, `ikfprintf`, `ksprintf`, `kbprintf`, `ikbprintf`.
- Low-level externals: none exposed at the signature level.
- Exceptions and error signals: none exposed at the signature level.

## Control Flow
The exposed API is pipeline-oriented: callers choose a destination or source, provide a typed format description, then the runtime walks that format to print or scan values in order.

## Dependencies
- Explicit module references in the signature: `Buffer`.
- Runtime/compiler primitive bindings: none exposed at the signature level.
- Packaging context: the file lives in the versioned stdcompat interface tree for OCaml `4.14`, so any consumer depends on this path matching the corresponding upstream compiler release.

## Integration Points
It sits between user-defined printers/parsers and I/O destinations such as strings, buffers, channels, or `Format.formatter` values. In stdcompat terms, this file is an API contract that other compatibility modules can re-export or adapt without depending directly on one compiler-version-specific standard library.

## Risks
- Because this is an interface-only file, semantic guarantees come from matching the upstream implementation; signature drift or missing declarations would break the compatibility contract during compilation.
- Typed formats catch many mistakes at compile time, but destination choice, custom printers, and side effects still affect behavior.
- The main maintenance risk is API parity across compiler versions: even small renames, labeling changes, or added helpers alter how stdcompat must present this module.

## Test/Build Signals
- Signature inventory from this file: `0` type declarations, `0` module types, `0` modules/functors, `13` `val` items, `0` `external` bindings, `0` exceptions.
- Build signal: this reportable surface is useful only if code compiled against OCaml `4.14` can resolve the same names, arities, labels, and abstract/public type boundaries shown here.
- Test signal: downstream compatibility checks should verify representative creation/use/error flows for the exported API categories and ensure no declarations disappear or change labels between supported compiler versions.
