# Research: sources/coccinelle/demos/janitorings/netdev_priv.c

## Purpose
A networking janitoring sample for migration away from `dev->priv` and toward `alloc_netdev(sizeof(*priv), ...)` style allocation. It includes both the direct field access and the more modern allocator idiom.

## Important APIs/Data Structures
- Concrete call/definition surface includes `foo`, `main`, `alloc_netdev`.
- Named record types appearing in the file include `net_device`, `priv`.

## Control Flow
`foo` reads `dev->priv` into a typed local. `main` declares locals and assigns `dev` from `alloc_netdev`, with the older `sizeof(struct priv)` form left as a comment and the preferred `sizeof(*priv)` form active.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `foo`, `alloc_netdev`.

## Integration Points
The snippet is part of the janitorings demo corpus and is meant to be fed to cleanup-oriented semantic patches that modernize or flag kernel-style code.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
