# Research: sources/coccinelle/Makefile.release

## Purpose

This makefile packages release artifacts, documentation, and binary distributions. Early active content includes `PACKAGE=$(PRJNAME)-$(VERSION)`.

## Important APIs/Data Structures

Key variables include `PACKAGE`, `CCPACKAGE`, `EXCLUDE`, `DOC`, `BINSRC`, `BINSRC-PY`, `EXCL`, `BINSRC2`, `BINSRC2-PY`, `TMP`, `OCAMLVERSION`, `GIT` .... Primary targets or pattern rules include `release-help`, `prerelease`, `fix-expected`, `release`, `package`, `package-src`, `package-nopython`, `package-python`, `srctar`, `bintar`, `staticbintar`, `bytecodetar` ....

## Control Flow

Execution is target-driven: `make` resolves rules such as `release-help` and follows prerequisite chains expanded from this file.

## Dependencies

The file depends on GNU make semantics plus the external tools named in its recipes or variables.

## Integration Points

It acts as a configuration surface consumed by sibling makefiles, configure output, or release scripts in this subset.

## Risks

Make behavior is sensitive to environment overrides, relative paths, and tool availability; small variable changes can alter the effective build graph.

## Test/Build Signals

Build or test signals are exposed through invocable targets such as `release-help`, `prerelease`, `fix-expected`, `release`, `package`, `package-src`, `package-nopython`, `package-python`.
