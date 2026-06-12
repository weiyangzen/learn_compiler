# Research: sources/coccinelle/demos/janitorings/string-array-decl-opti.c

## Purpose
A declaration-style corpus that mixes string literals, macros, `NULL`, array declarations, and invalid-looking initializers. It is useful for janitor rules that recommend `const`, array forms, or better string storage declarations.

## Important APIs/Data Structures
- Preprocessor symbols defined locally include `MYSTR`, `MYSTR2`.

## Control Flow
There is no executable control flow. The file is a flat set of declarations whose initializer spellings are the relevant signal.

## Dependencies
- Dependencies are implicit and come from the surrounding Coccinelle tree rather than from local imports or includes.

## Integration Points
The snippet is part of the janitorings demo corpus and is meant to be fed to cleanup-oriented semantic patches that modernize or flag kernel-style code.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
