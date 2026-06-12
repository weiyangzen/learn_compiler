# Research: sources/coccinelle/Makefile.package

## Purpose

This makefile fragment discovers optional ocamlfind packages and turns them into link flags. Early active content includes `LINK_BYTECODE :=`.

## Important APIs/Data Structures

Key variables include `LINK_BYTECODE`, `LINK_NATIVE`, `BYTECODE_MODULE`, `NATIVE_MODULE`.

## Control Flow

Execution is declarative: downstream make invocations consume the variables and implicit rules defined here.

## Dependencies

The file depends on GNU make semantics plus the external tools named in its recipes or variables.

## Integration Points

It acts as a configuration surface consumed by sibling makefiles, configure output, or release scripts in this subset.

## Risks

Make behavior is sensitive to environment overrides, relative paths, and tool availability; small variable changes can alter the effective build graph.

## Test/Build Signals

This fragment exposes no direct target, so validation comes from parent make invocations that consume it.
