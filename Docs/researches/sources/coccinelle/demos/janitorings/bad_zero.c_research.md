# Research: sources/coccinelle/demos/janitorings/bad_zero.c

## Purpose
A kernel-janitor demo that checks comparisons and assignments against zero-valued pointers or sentinel results. It provides one `ERR_PTR` return chain and one dereference site that should attract cleanup or bug-finding rules.

## Important APIs/Data Structures
- Concrete call/definition surface includes `main`.
- Named record types appearing in the file include `netdev`.

## Control Flow
`f` returns an error pointer, `g` forwards it unchanged, and `h` stores the result and dereferences `x->foo`. The interesting flow is the propagation of a sentinel-like value into an unsafe use.

## Dependencies
- Dependencies are implicit and come from the surrounding Coccinelle tree rather than from local imports or includes.

## Integration Points
The snippet is part of the janitorings demo corpus and is meant to be fed to cleanup-oriented semantic patches that modernize or flag kernel-style code.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
