# Research: sources/coccinelle/ocaml/Makefile.doc

## Purpose
This Makefile builds API documentation for the OCaml scripting library, producing both HTML and manpage-style documentation from `coccilib.ml` and `ast_c.ml`.

## Important APIs/Data Structures
- Includes `../Makefile.config` and optionally `../Makefile.local`.
- Targets: `doc`, `html`, `man`, `cleandoc`.
- Output directories under `../docs/html` and `../docs/man`.
- Uses `OCAMLDOC` with flags that hide `Pervasives` and `Exposed_modules`.

## Control Flow
The default documentation target builds both HTML and man output. Each output depends on `coccilib.cmi` and `../parsing_c/ast_c.cmi`, ensures the destination directory exists, and then runs `ocamldoc` with mode-specific flags. `cleandoc` removes generated docs unless `KEEP_GENERATED` is set.

## Dependencies
It depends on configured make variables, OCaml documentation tooling, compiled interface artifacts, and the docs destination directory.

## Integration Points
`install.txt` documents documentation dependencies like hevea and TeX packages, while this file is the direct local build recipe for OCaml scripting docs.

## Risks
Documentation generation depends on already-built `.cmi` files and the presence of `ocamldoc`. Hidden-module choices also shape what public API users actually see.

## Test/Build Signals
Successful `make doc` or `make docs` provides a strong signal that the OCaml scripting surface and its dependencies are internally consistent enough for documentation extraction.
