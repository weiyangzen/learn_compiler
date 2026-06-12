# Research: sources/ccache/src/ccache/storage/types.hpp

## Purpose
Defines small shared storage-layer utility types.

## Important APIs/data structures
Introduces `storage::EntryWriter` as a callback alias and `storage::Overwrite` with values `yes` and `no`.

## Control flow
`Overwrite` is the important behavioral switch: callers use it to express whether a backend may skip writing an already-present entry. `EntryWriter` provides an abstraction for code that wants to materialize storage entries by path.

## Dependencies
Only standard functional and string headers are required.

## Integration points
`Overwrite` is used across local storage, remote backends, helper IPC, and top-level storage orchestration. This header is therefore a tiny but widely shared contract.

## Risks
Because the enum is reused everywhere, changing its meaning would create subtle cross-backend inconsistencies. The callback alias is generic enough that its exact ownership and lifetime expectations must be documented elsewhere.

## Test/build signals
The small size makes build breakage unlikely; runtime correctness comes from consistent interpretation across all storage implementations.
