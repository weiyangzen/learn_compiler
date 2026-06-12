# Research: sources/coccinelle/ocaml/no_prepare_ocamlcocci.mli

## Purpose
This interface declares the unsupported-OCaml-scripting compatibility surface. It keeps the fallback implementation interchangeable with the full scripting-enabled implementation.

## Important APIs/data structures
It exposes `ocaml_support`, exceptions `CompileFailure` and `LinkFailure`, and the standard prepare/load/cleanup/test functions: `prepare`, `prepare_simple`, `load_file`, `clean_file`, and `test`.

## Control flow
There is no runtime control flow in the interface. The intended behavior, established by the implementation, is that prepare functions reject OCaml-scripting use while the other functions remain harmless.

## Dependencies
The only semantic dependency visible here is `Ast_cocci.rule list` in the `prepare` signature, which shows that the module participates at the semantic-patch compilation boundary.

## Integration points
This signature matches `prepare_ocamlcocci.mli` and is mirrored by `yes_prepare_ocamlcocci.mli`. That lets a higher-level alias or build choice swap implementations without changing callers.

## Risks
The interface is intentionally small, but it preserves exceptions that may never actually be raised by the stub implementation except through prepare-time failures. Consumers must not assume that `load_file` or `test` imply real OCaml support just because the functions exist.

## Test/build signals
The strongest build signal is interface parity with the supported implementation. The `ocaml_support` value is the runtime capability check exposed to callers.
