# Research: sources/coccinelle/bundles/Makefile.bundles

## Purpose

This makefile provides shared OCaml bundle build rules. Early active content includes `OCAML_INCLUDE_FLAGS := -I $(SRC_DIR)`.

## Important APIs/Data Structures

Key variables include `OCAML_INCLUDE_FLAGS`, `OCAMLFLAGS`, `OCAMLC_CMD`, `OCAMLOPT_CMD`, `OCAMLMKLIB_CMD`, `OCAMLDEP_CMD`, `OCAMLC_LDFLAGS`, `OCAMLOPT_LDFLAGS`, `OCAMLCCFLAGS+`, `SIDEPRODUCTS+`, `yacc_files`, `lex_files` .... Primary targets or pattern rules include `all`, `all-build`, `all-build-targets`, `all.opt`, `all-opt-build`, `all-opt-build-targets`, `clean`, `depend`, `depend-rec`, `%.ml`, `%.cmi`, `%.cmo` .... Included fragments are `../../Makefile.config`, `../../Makefile.local`, `.depend`, `.depend`.

## Control Flow

Execution is target-driven: `make` resolves rules such as `all` and follows prerequisite chains expanded from this file. Inclusion order matters because imported fragments can override variables or add prerequisite logic.

## Dependencies

The file depends on GNU make semantics plus the external tools named in its recipes or variables. Local dependencies include included fragments such as `../../Makefile.config`, `../../Makefile.local`, `.depend`, `.depend`.

## Integration Points

It acts as a configuration surface consumed by sibling makefiles, configure output, or release scripts in this subset.

## Risks

Make behavior is sensitive to environment overrides, relative paths, and tool availability; small variable changes can alter the effective build graph. Because behavior is split across included fragments, failures often require reasoning about the merged make state instead of this file alone.

## Test/Build Signals

Build or test signals are exposed through invocable targets such as `all`, `all-build`, `all-build-targets`, `all.opt`, `all-opt-build`, `all-opt-build-targets`, `clean`, `depend`.
