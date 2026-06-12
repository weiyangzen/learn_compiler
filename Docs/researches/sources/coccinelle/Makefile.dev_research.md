# Research: sources/coccinelle/Makefile.dev

## Purpose

This makefile collects maintainer-only website and packaging helpers. Early active content includes `WEBBASE=~/website`.

## Important APIs/Data Structures

Key variables include `WEBBASE`, `WEBSITE`, `BRANCH`, `RELEASE`, `CODENAME`, `IDX`. Primary targets or pattern rules include `website`, `ubuntu`.

## Control Flow

Execution is target-driven: `make` resolves rules such as `website` and follows prerequisite chains expanded from this file.

## Dependencies

The file depends on GNU make semantics plus the external tools named in its recipes or variables.

## Integration Points

It acts as a configuration surface consumed by sibling makefiles, configure output, or release scripts in this subset.

## Risks

Make behavior is sensitive to environment overrides, relative paths, and tool availability; small variable changes can alter the effective build graph.

## Test/Build Signals

Build or test signals are exposed through invocable targets such as `website`, `ubuntu`.
