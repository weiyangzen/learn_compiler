# Research: sources/coccinelle/demos/janitorings/list_for_each_safe.c

## Purpose
A macro-usage sample contrasting `list_for_each_safe` with `list_for_each`. It exists so janitor scripts can recognize or transform the safe variant separately from the plain variant.

## Important APIs/Data Structures
- Concrete call/definition surface includes `main`, `list_for_each_safe`, `list_for_each`.

## Control Flow
The function contains two macro-based loops, each incrementing `i`. The macros hide the iteration mechanics, so the source focuses on the syntactic distinction between the two traversal forms.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `list_for_each_safe`, `list_for_each`.

## Integration Points
The snippet is part of the janitorings demo corpus and is meant to be fed to cleanup-oriented semantic patches that modernize or flag kernel-style code.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
