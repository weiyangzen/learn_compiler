# Research: sources/coccinelle/bundles/menhirLib/Makefile

## Purpose

This makefile integrates the bundled Menhir sources into the surrounding Coccinelle build. Early active content includes `MENHIR_VERSION=20181113`.

## Important APIs/Data Structures

Key variables include `MENHIR_VERSION`, `PACKAGE_DIR`, `MENHIR_MODULES`, `MERE_INTERFACES`, `PRODUCTS`, `SIDEPRODUCTS`, `SIDEPRODUCTS_BYTECODE`, `SIDEPRODUCTS_NATIVE`, `OTHERS`, `SRC_DIR`, `GENERATED_SOURCE_FILES`, `CLEANOTHERS` .... Primary targets or pattern rules include `depend`, `distclean`, `standard.mly`. Included fragments are `../Makefile.bundles`, `../../Makefile.package`.

## Control Flow

Execution is target-driven: `make` resolves rules such as `depend` and follows prerequisite chains expanded from this file. Inclusion order matters because imported fragments can override variables or add prerequisite logic.

## Dependencies

The file depends on GNU make semantics plus the external tools named in its recipes or variables. Local dependencies include included fragments such as `../Makefile.bundles`, `../../Makefile.package`.

## Integration Points

It connects vendored Menhir modules, generated parser assets, and parent Coccinelle build targets.

## Risks

Make behavior is sensitive to environment overrides, relative paths, and tool availability; small variable changes can alter the effective build graph. Because behavior is split across included fragments, failures often require reasoning about the merged make state instead of this file alone.

## Test/Build Signals

Build or test signals are exposed through invocable targets such as `depend`, `distclean`, `standard.mly`.
