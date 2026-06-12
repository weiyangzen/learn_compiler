# Research: sources/coccinelle/Makefile.am

## Purpose

This Automake stub exists to drive autoreconf setup inclusion, not the project build itself. Early active content includes `ACLOCAL_AMFLAGS = -I setup --install`.

## Important APIs/Data Structures

Key variables include `ACLOCAL_AMFLAGS`.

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
