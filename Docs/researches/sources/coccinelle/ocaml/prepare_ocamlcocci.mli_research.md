# Research: sources/coccinelle/ocaml/prepare_ocamlcocci.mli

## Purpose
This interface defines the abstract contract for preparing, compiling, loading, and cleaning OCaml semantic-patch code, independent of whether support is actually enabled.

## Important APIs/data structures
It exposes `ocaml_support`, exceptions `CompileFailure` and `LinkFailure`, and functions `prepare`, `prepare_simple`, `load_file`, `clean_file`, and `test`. `prepare` consumes a semantic-patch filename and an `Ast_cocci.rule list`, returning an optional generated ML file path.

## Control flow
The file itself has no control flow. The key lifecycle implied by the API is: detect or generate ML via `prepare`, optionally support standalone ML via `prepare_simple`, dynload it with `load_file`, later remove artifacts with `clean_file`, and inspect registered functions through `test`.

## Dependencies
The interface depends only on `Ast_cocci.rule list` at the type level, but the companion implementations reveal broader coupling to script generation, dynlink, and compiler toolchain management.

## Integration points
This is the common surface shared by `yes_prepare_ocamlcocci` and `no_prepare_ocamlcocci`. Higher-level code can call through this signature without knowing whether the build supports full OCaml scripting.

## Risks
Because the interface hides two very different implementations, callers must check `ocaml_support` and handle exceptions rather than assuming all functions are meaningful in all builds. The `string option` return from `prepare` also makes it easy to conflate “no OCaml script present” with “OCaml unsupported” unless errors are handled carefully.

## Test/build signals
The presence of paired supported/unsupported implementations is itself a build signal. Consistency across those implementations is required for this interface to remain a safe abstraction boundary.
