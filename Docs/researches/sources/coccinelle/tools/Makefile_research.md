# Research: sources/coccinelle/tools/Makefile

## Purpose
This Makefile defines how the Coccinelle tools helper programs are built, linked, and cleaned. It captures tool-level build composition rather than semantic-patch logic.

## Important APIs/data structures
Primary targets: all, all.opt, gitgrep, gitsort, process_isoprofile, alloc_free, bridge, install_bridge. Important variables: OCAMLCFLAGS, OPTFLAGS, SYSLIBS, INCLUDE, LIBS, OCAMLC_CMD, OCAMLOPT_CMD, OCAMLDEP_CMD, OCAMLMKTOP_CMD, OCAMLYACC_CMD.

## Control flow
Build control flows through standard make dependency resolution across targets such as all, all.opt, gitgrep, gitsort, process_isoprofile, alloc_free. Variable expansion selects compilers, flags, and generated outputs before shell recipes execute.

## Dependencies
Dependencies are encoded as make prerequisites plus the external compilers/interpreters referenced by the recipes. OCaml toolchain components are part of the build surface. C compilation is also part of the dependency graph for native helper programs.

## Integration points
This file is the entrypoint that turns the source files in the same directory into runnable helper binaries or scripts used around Coccinelle.

## Risks
The main risks are environment drift in compiler paths, implicit tool availability, and stale dependency assumptions inside handwritten recipes. Small Makefile changes can break build orchestration even when the source code itself is unchanged.

## Test/build signals
The strongest signal is a clean `make` run for the declared targets, followed by successful execution of the produced tools in their expected scripts or test harnesses.
