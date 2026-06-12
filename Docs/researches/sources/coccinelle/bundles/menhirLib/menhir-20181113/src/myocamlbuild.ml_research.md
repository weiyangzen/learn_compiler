# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/myocamlbuild.ml

## Purpose
`myocamlbuild.ml` customizes ocamlbuild rules for Menhir itself. It handles parser-source selection, `.messages` generation and completeness checks, `for-pack` tagging, and a few compatibility shims for older OCaml versions.

## Important APIs/data structures
The `Compatibility` submodules recreate selected ASCII capitalization helpers for 4.02/4.03 compatibility. Build-rule helpers include `lines`, `noncomment`, `cmx`, `for_pack`, `compile_errors`, `generic_compile_errors`, `list_errors`, `compare_errors`, `completeness_check`, `generic_completeness_check`, `fancy`, `parser_configuration`, `sdk`, and `flags`.

## Control flow
At `After_rules`, the script installs custom rules and flags, chooses either the fancy or yacc parser by copying source files to canonical targets, optionally wires Menhir-based `.messages` compilation and completeness checking, and applies `for-pack(...)` tags based on `sdk`. Several helper rules wrap `Options.ocamlyacc` invocations with Menhir-specific flags such as `--compile-errors`, `--list-errors`, and `--compare-errors`.

## Dependencies
It depends on `Ocamlbuild_plugin`, `Command`, ocamlbuild tagging/rule APIs, `Options.ocamlyacc`, and Menhir CLI behavior.

## Integration points
This file ties source layout, parser generation, message completeness checking, and packaging structure together. It is the main build-system integration point for this Menhir subtree.

## Risks
The build script encodes naming conventions (`%Messages.messages`, `.mlpack` modules, parser file names) and assumes ocamlbuild semantics. Compatibility helpers reduce deprecation pain but also fossilize behavior around older OCaml versions. Failures here surface as missing generated files or incomplete dependency tracking rather than ordinary runtime bugs.

## Test/build signals
This file is itself a build-signal hub: successful parser copying, generated `parserMessages.ml`, completeness witness generation, and correct `for-pack` tagging all validate its behavior. Build logs are the primary feedback mechanism.
