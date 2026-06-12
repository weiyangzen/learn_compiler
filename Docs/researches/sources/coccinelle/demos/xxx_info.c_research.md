# Research: sources/coccinelle/demos/xxx_info.c

## Purpose
A kernel-style information callback demo that acquires a `scsi` object, reports an error if missing, prints a formatted value otherwise, and releases the object. It is representative of `_info` helper patterns and cleanup obligations.

## Important APIs/Data Structures
- Concrete call/definition surface includes `wd7000_info`, `scsi_get`, `kprintf`, `scsi_put`.

## Control Flow
`wd7000_info` computes a local float, calls `scsi_get()`, returns early on failure, prints a derived field when successful, releases the resource with `scsi_put(y)`, and returns zero.

## Dependencies
- The sample assumes surrounding declarations or stubs for external symbols such as `wd7000_info`, `scsi_get`, `kprintf`, `scsi_put`.

## Integration Points
The file integrates as one small input in the Coccinelle demos tree and is typically paired with a `.cocci` rule, parser mode, or scripting backend that demonstrates one focused behavior.

## Risks
Most demo snippets are intentionally incomplete or toy-sized, so standalone compilation is not the goal; their meaning depends on the paired semantic patch, parser mode, or analysis pass.

## Test/Build Signals
These files are primarily exercised by running `spatch`/`spatch.opt`, parser smoke tests, or scripting demos against them rather than by compiling them into production binaries.
