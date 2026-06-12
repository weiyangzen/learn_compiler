# Research: sources/coccinelle/demos/janitorings/netdev_find_allocfunc.c

## Purpose
A tiny networking demo that returns `alloc_netdev(..., ether_setup)` from `alloc_etherdev`. It is meant for rules that infer specialized allocation helpers from generic allocator arguments.

## Important APIs/Data Structures
- Concrete call/definition surface includes `alloc_etherdev`, `alloc_netdev`.
- Named record types appearing in the file include `net_device`.

## Control Flow
There is a single return statement wrapping one allocator call. All interesting data is in the constant format string and setup callback passed to `alloc_netdev`.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `alloc_etherdev`, `alloc_netdev`.

## Integration Points
The snippet is part of the janitorings demo corpus and is meant to be fed to cleanup-oriented semantic patches that modernize or flag kernel-style code.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
