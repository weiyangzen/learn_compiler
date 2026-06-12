# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/demos/obsolete/Makefile.shared

## Purpose

This makefile builds or orchestrates a Menhir demo subtree. Early active content includes `ifndef MENHIR`.

## Important APIs/Data Structures

Key variables include `COLD`. Primary targets or pattern rules include `%.cmi`, `%.cmo`, `%.ml`, `%.ml.d`, `%.mli.d`. Included fragments are `$(patsubst %.mli,%.mli.d,$(wildcard *.mli))`, `$(patsubst %.ml,%.ml.d,$(wildcard *.ml))`, `$(patsubst %.mll,%.ml.d,$(wildcard *.mll))`, `$(1).d`.

## Control Flow

Execution is target-driven: `make` resolves rules such as `%.cmi` and follows prerequisite chains expanded from this file. Inclusion order matters because imported fragments can override variables or add prerequisite logic.

## Dependencies

The file depends on GNU make semantics plus the external tools named in its recipes or variables. Local dependencies include included fragments such as `$(patsubst %.mli,%.mli.d,$(wildcard *.mli))`, `$(patsubst %.ml,%.ml.d,$(wildcard *.ml))`, `$(patsubst %.mll,%.ml.d,$(wildcard *.mll))`, `$(1).d`.

## Integration Points

It connects vendored Menhir modules, generated parser assets, and parent Coccinelle build targets.

## Risks

Make behavior is sensitive to environment overrides, relative paths, and tool availability; small variable changes can alter the effective build graph. Because behavior is split across included fragments, failures often require reasoning about the merged make state instead of this file alone.

## Test/Build Signals

Build or test signals are exposed through invocable targets such as `%.cmi`, `%.cmo`, `%.ml`, `%.ml.d`, `%.mli.d`.
