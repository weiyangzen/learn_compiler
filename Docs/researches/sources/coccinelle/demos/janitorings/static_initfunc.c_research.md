# Research: sources/coccinelle/demos/janitorings/static_initfunc.c

## Purpose
A sample for checking `module_init` candidates and the expected `static`/`__init` qualifiers on init functions. It provides four near-identical signatures with only qualifier differences.

## Important APIs/Data Structures
- Concrete call/definition surface includes `foo1`, `foo2`, `foo3`, `foo4`, `module_init`.

## Control Flow
Each function body is empty; the meaningful structure is the declaration form. The trailing `module_init(foo1); module_init(foo2);` lines identify which functions are actual registration targets.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `foo1`, `foo2`, `foo3`, `foo4`, `module_init`.

## Integration Points
The snippet is part of the janitorings demo corpus and is meant to be fed to cleanup-oriented semantic patches that modernize or flag kernel-style code.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
