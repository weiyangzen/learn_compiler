# Research: sources/babeltrace/LICENSES/Autoconf-exception-2.0.txt

## Purpose
Stores the Autoconf special exception text that allows distributing generated `configure` scripts without applying GPL terms to those generated outputs.

## Important APIs/data structures
The document defines the exception boundary between Autoconf data portions copied into generated scripts and non-data Autoconf implementation material.

## Control flow
Autoconf processes `configure.ac` and macros into generated scripts. This exception explains how the generated output can be copied, distributed, and modified without inheriting the full GPL terms of Autoconf itself.

## Dependencies
Depends on Autoconf-generated build artifacts and SPDX or license metadata elsewhere in the tree. It is included in the release distribution through `Makefile.am`.

## Integration points
Integrates with the Autotools bootstrap path, release tarballs, and compliance checks for generated `configure` scripts.

## Risks
Removing or modifying the exception text can complicate redistribution of generated build scripts. The exception is specific to Autoconf behavior and should not be generalized to unrelated macros without matching license terms.

## Test/build signals
Build tools do not execute this file. Packaging audits and license scanners are the main validation signals; `autoreconf` and `make distcheck` indirectly rely on the surrounding licensing set being complete.
