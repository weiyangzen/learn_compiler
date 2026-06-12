# Research: sources/gcc/gcc/testsuite/gcc.dg/compat/small-struct-defs.h

## Purpose
Defines compact scalar aggregates used by the small-struct by-value tests.

## Important APIs/Data Structures
Locally defined aggregate types include `Sc`, `Ss`, `Si`, `Ssc`, `Scs`, `Sic`, `Sci`, `Ssi`, `Sis`, `Scsi`.

## Control Flow
There is no runtime control flow here. The file contributes a catalog of typedefs that other TUs include before generating initializer, checker, and call wrappers.

## Dependencies
This file has no textual includes of its own.

## Integration Points
It is a shared helper consumed by sibling files in the `small-struct` test family, not a standalone executable test.

## Risks
The main risk is ABI drift between translation units compiled with slightly different target options or warning/attribute configurations.

## Test/Build Signals
No `dg-*` directives are present in this file itself; it inherits execution context from the surrounding testsuite build.
