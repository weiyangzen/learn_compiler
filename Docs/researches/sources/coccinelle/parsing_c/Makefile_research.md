# Research: sources/coccinelle/parsing_c/Makefile

## Purpose
This makefile fragment declares the `parsing_c` library target and delegates the actual build rules to a shared library makefile one directory up.

## Important APIs/data structures
The file defines a single variable, `LIBRARY=parsing_c`, then includes `../Makefile.library`. The effective build behavior therefore comes from the shared makefile contract rather than local rules.

## Control flow
Make evaluation sets `LIBRARY` and immediately imports the common library-building logic. There are no local targets, conditionals, or recipes in this file.

## Dependencies
Its only direct dependency is `../Makefile.library`. Indirectly, it participates in building the parser-related modules that are exposed to OCaml scripts through `exposed_modules` and `coccilib`.

## Integration points
The `parsing_c` library name lines up with comments in `exposed_modules.ml` and `exposed_modules.mli`, where modules such as `Token_c`, `Ast_c`, `Parse_c`, `Parser_c`, and `Pretty_print_c` are identified as coming from the `parsing_c` subsystem.

## Risks
Because all behavior is delegated, local maintainers must understand the shared makefile conventions. Any mismatch between the library name expected by that common logic and the modules actually present in `parsing_c` will surface elsewhere, not here.

## Test/build signals
This file is itself a build signal: it is the only listed source that directly configures make-based library construction. The lack of local targets suggests standardized build handling across sibling libraries.
