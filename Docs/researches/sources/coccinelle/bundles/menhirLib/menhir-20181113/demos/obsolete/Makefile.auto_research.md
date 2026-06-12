# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/demos/obsolete/Makefile.auto

## Purpose

This makefile builds or orchestrates a Menhir demo subtree. Early active content includes `$(foreach module,$(wildcard *.mly),$(eval $(call menhir_monomodule,$(patsubst %.mly,%,$(module)),)))`.

## Important APIs/Data Structures

This file mainly exposes variables and rules rather than callable APIs.

## Control Flow

Execution is declarative: downstream make invocations consume the variables and implicit rules defined here.

## Dependencies

The file depends on GNU make semantics plus the external tools named in its recipes or variables.

## Integration Points

It connects vendored Menhir modules, generated parser assets, and parent Coccinelle build targets.

## Risks

Make behavior is sensitive to environment overrides, relative paths, and tool availability; small variable changes can alter the effective build graph.

## Test/Build Signals

This fragment exposes no direct target, so validation comes from parent make invocations that consume it.
