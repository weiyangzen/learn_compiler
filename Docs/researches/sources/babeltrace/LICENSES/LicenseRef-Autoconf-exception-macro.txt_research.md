# Research: sources/babeltrace/LICENSES/LicenseRef-Autoconf-exception-macro.txt

## Purpose
Provides a project-local license reference for Autoconf Archive macro exceptions covering generated `configure` script output.

## Important APIs/data structures
The document defines the exception allowing generated configure scripts to be copied, distributed, and modified without applying GPL terms from the macro to the generated script.

## Control flow
Autoconf Archive macros are processed during `autoreconf` or `configure` generation. The exception applies to output scripts generated from those macros.

## Dependencies
Depends on Autoconf Archive macro use in `m4/` and on package distribution including this LicenseRef text.

## Integration points
Integrates with bootstrap/autoreconf workflows, release tarball licensing, SPDX LicenseRef resolution, and downstream audits.

## Risks
LicenseRef identifiers are project-specific and need the corresponding text to be shipped. Omitting this file leaves scanners unable to resolve the exception.

## Test/build signals
No executable behavior. Validation comes from SPDX scanning and release packaging checks.
