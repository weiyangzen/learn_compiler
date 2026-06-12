# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/Makefile

## Purpose

This makefile integrates the bundled Menhir sources into the surrounding Coccinelle build. Early active content includes `ifndef PREFIX`.

## Important APIs/Data Structures

Key variables include `bindir`, `docdir`, `libdir`, `mandir`, `MANS`, `DOCS`, `MLYLIB`, `OBJ`, `EXE`, `OS_TYPE`, `MENHIRLIB_MODULES`, `BUILDDIR` .... Primary targets or pattern rules include `all`, `install`, `uninstall`.

## Control Flow

Execution is target-driven: `make` resolves rules such as `all` and follows prerequisite chains expanded from this file.

## Dependencies

The file depends on GNU make semantics plus the external tools named in its recipes or variables.

## Integration Points

It connects vendored Menhir modules, generated parser assets, and parent Coccinelle build targets.

## Risks

Make behavior is sensitive to environment overrides, relative paths, and tool availability; small variable changes can alter the effective build graph.

## Test/Build Signals

Build or test signals are exposed through invocable targets such as `all`, `install`, `uninstall`.
