# Research: sources/coccinelle/Makefile

## Purpose

This makefile is a top-level build entrypoint for the local subtree. Early active content includes `ifneq ($(MAKECMDGOALS),clean)`.

## Important APIs/Data Structures

Key variables include `CORE_LIBRARIES`, `LIBRARIES`, `TOOLS`, `DEPEND_METHOD`, `SOURCES_commons`, `SOURCES_globals`, `CLEAN_globals`, `SOURCES_ctl`, `SOURCES_parsing_cocci`, `SOURCES_parsing_c`, `SOURCES_ocaml`, `CLEAN_ocaml` .... Primary targets or pattern rules include `check-cpp`, `check-cpp-html`, `install`, `install-bash`, `install-metainfo`, `install-python`. Included fragments are `Makefile.libs`, `Makefile.config`, `Makefile.local`, `Makefile.package`, `.depend`, `$(addsuffix .d,$(ml_and_mli_files_but_menhir))`, `parsing_cocci/parser_cocci_menhir.mly.d`.

## Control Flow

Execution is target-driven: `make` resolves rules such as `check-cpp` and follows prerequisite chains expanded from this file. Inclusion order matters because imported fragments can override variables or add prerequisite logic.

## Dependencies

The file depends on GNU make semantics plus the external tools named in its recipes or variables. Local dependencies include included fragments such as `Makefile.libs`, `Makefile.config`, `Makefile.local`, `Makefile.package`, `.depend`, `$(addsuffix .d,$(ml_and_mli_files_but_menhir))`.

## Integration Points

It acts as a configuration surface consumed by sibling makefiles, configure output, or release scripts in this subset.

## Risks

Make behavior is sensitive to environment overrides, relative paths, and tool availability; small variable changes can alter the effective build graph. Because behavior is split across included fragments, failures often require reasoning about the merged make state instead of this file alone.

## Test/Build Signals

Build or test signals are exposed through invocable targets such as `check-cpp`, `check-cpp-html`, `install`, `install-bash`, `install-metainfo`, `install-python`.
