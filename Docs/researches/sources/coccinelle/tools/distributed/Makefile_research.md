# Research: sources/coccinelle/tools/distributed/Makefile

## Purpose
This Makefile defines how the distributed tooling helper programs are built, linked, and cleaned. It captures tool-level build composition rather than semantic-patch logic.

## Important APIs/data structures
Primary targets: all, spatch_linux, install, cleanup, clean.

## Control flow
Build control flows through standard make dependency resolution across targets such as all, spatch_linux, install, cleanup, clean. Variable expansion selects compilers, flags, and generated outputs before shell recipes execute.

## Dependencies
Dependencies are encoded as make prerequisites plus the external compilers/interpreters referenced by the recipes. OCaml toolchain components are part of the build surface. C compilation is also part of the dependency graph for native helper programs.

## Integration points
This file is the entrypoint that turns the source files in the same directory into runnable helper binaries or scripts used around Coccinelle. It specifically integrates the distributed helper components that launch or clean remote `spatch` jobs.

## Risks
The main risks are environment drift in compiler paths, implicit tool availability, and stale dependency assumptions inside handwritten recipes. Small Makefile changes can break build orchestration even when the source code itself is unchanged.

## Test/build signals
The strongest signal is a clean `make` run for the declared targets, followed by successful execution of the produced tools in their expected scripts or test harnesses.
