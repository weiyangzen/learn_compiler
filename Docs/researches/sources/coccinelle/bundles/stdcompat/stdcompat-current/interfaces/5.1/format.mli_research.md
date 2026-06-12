# Research: sources/coccinelle/bundles/stdcompat/stdcompat-current/interfaces/5.1/format.mli

## Purpose
Defines pretty-printing boxes, formatters, tags, and typed formatting control used by the OCaml pretty-printing engine. This `format` interface is the OCaml `5.1` snapshot carried under `stdcompat-current/interfaces` so downstream code can type-check against a stable signature while tracking upstream standard-library evolution.

## Important APIs/Data Structures
- Key types: `formatter`, `geometry`, `stag`, `tag`, `formatter_out_functions`, `formatter_stag_functions`, `symbolic_output_item`, `symbolic_output_buffer`.
- Module and functor surface: none exposed at the signature level.
- Representative values/functions: `pp_open_box`, `open_box`, `pp_close_box`, `close_box`, `pp_open_hbox`, `open_hbox`, `pp_open_vbox`, `open_vbox`, `pp_open_hvbox`, `open_hvbox`, `pp_open_hovbox`, `open_hovbox`.
- Low-level externals: none exposed at the signature level.
- Exceptions and error signals: none exposed at the signature level.

## Control Flow
The exposed API is pipeline-oriented: callers choose a destination or source, provide a typed format description, then the runtime walks that format to print or scan values in order.

## Dependencies
- Explicit module references in the signature: `Domain`, `DLS`, `Buffer`, `Seq`, `Either`.
- Runtime/compiler primitive bindings: none exposed at the signature level.
- Packaging context: the file lives in the versioned stdcompat interface tree for OCaml `5.1`, so any consumer depends on this path matching the corresponding upstream compiler release.

## Integration Points
It sits between user-defined printers/parsers and I/O destinations such as strings, buffers, channels, or `Format.formatter` values. In stdcompat terms, this file is an API contract that other compatibility modules can re-export or adapt without depending directly on one compiler-version-specific standard library.

## Risks
- Because this is an interface-only file, semantic guarantees come from matching the upstream implementation; signature drift or missing declarations would break the compatibility contract during compilation.
- The main maintenance risk is API parity across compiler versions: even small renames, labeling changes, or added helpers alter how stdcompat must present this module.

## Test/Build Signals
- Signature inventory from this file: `8` type declarations, `0` module types, `0` modules/functors, `147` `val` items, `0` `external` bindings, `0` exceptions.
- Build signal: this reportable surface is useful only if code compiled against OCaml `5.1` can resolve the same names, arities, labels, and abstract/public type boundaries shown here.
- Test signal: downstream compatibility checks should verify representative creation/use/error flows for the exported API categories and ensure no declarations disappear or change labels between supported compiler versions.
