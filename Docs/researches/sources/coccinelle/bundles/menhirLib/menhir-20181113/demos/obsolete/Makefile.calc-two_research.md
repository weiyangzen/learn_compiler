# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/demos/obsolete/Makefile.calc-two

## Purpose

This makefile builds or orchestrates a Menhir demo subtree. Early active content includes `ifndef MENHIR`.

## Important APIs/Data Structures

Key variables include `PGFLAGS`, `GENERATED`, `MODULES`, `EXECUTABLE`, `OCAMLDEPWRAPPER`. Included fragments are `../Makefile.shared`.

## Control Flow

Execution is declarative: downstream make invocations consume the variables and implicit rules defined here. Inclusion order matters because imported fragments can override variables or add prerequisite logic.

## Dependencies

The file depends on GNU make semantics plus the external tools named in its recipes or variables. Local dependencies include included fragments such as `../Makefile.shared`.

## Integration Points

It connects vendored Menhir modules, generated parser assets, and parent Coccinelle build targets.

## Risks

Make behavior is sensitive to environment overrides, relative paths, and tool availability; small variable changes can alter the effective build graph. Because behavior is split across included fragments, failures often require reasoning about the merged make state instead of this file alone.

## Test/Build Signals

This fragment exposes no direct target, so validation comes from parent make invocations that consume it.
