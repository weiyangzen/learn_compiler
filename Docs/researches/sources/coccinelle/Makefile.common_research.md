# Research: sources/coccinelle/Makefile.common

## Purpose

This makefile fragment injects shared implicit rules and cleanup policy into project makefiles. Early active content includes `export BUILD_OPT`.

## Important APIs/Data Structures

Primary targets or pattern rules include `%.cmo`.

## Control Flow

Execution is target-driven: `make` resolves rules such as `%.cmo` and follows prerequisite chains expanded from this file.

## Dependencies

The file depends on GNU make semantics plus the external tools named in its recipes or variables.

## Integration Points

It acts as a configuration surface consumed by sibling makefiles, configure output, or release scripts in this subset.

## Risks

Make behavior is sensitive to environment overrides, relative paths, and tool availability; small variable changes can alter the effective build graph.

## Test/Build Signals

Build or test signals are exposed through invocable targets such as `%.cmo`.
