# Research: sources/coccinelle/demos/janitorings/useless_cast.c

## Purpose
A cleanup demo for spotting unnecessary casts around `dev->priv` style accesses and redundant scalar casts in comparisons. It combines pointer-cast examples with one casted `ssize_t` comparison.

## Important APIs/Data Structures
- Concrete call/definition surface includes `f`.
- Named record types appearing in the file include `device`, `netdev_private`, `netdev_private2`, `net_device`.

## Control Flow
Top-level declarations model the pointer-cast cases, then `f` performs a casted comparison inside a single `if`. The file is mostly declarative, with one small executable check at the end.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `f`.

## Integration Points
The snippet is part of the janitorings demo corpus and is meant to be fed to cleanup-oriented semantic patches that modernize or flag kernel-style code.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
