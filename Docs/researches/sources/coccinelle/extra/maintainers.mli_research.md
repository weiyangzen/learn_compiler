# Research: sources/coccinelle/extra/maintainers.mli

## Purpose
This interface exposes the subsystem ownership metadata model and helper functions for indexing, serialization, and naive generation.

## Important APIs/Data Structures
- Public types: `subsystem_info`, `subsystem`, `dir`, `maintainers`.
- Lookup helpers: `mk_inverted_index_subsystem`, `subsystem_to_hash`.
- Parse/unparse and generation functions.
- `check_up_to_date` for directory-level freshness checks.

## Control Flow
The interface reflects two main use cases: metadata maintenance and runtime lookup from directories to subsystem information.

## Dependencies
It depends on `Common` for filename types and basic aliases.

## Integration Points
The comments identify consumers in `tools/meta_files` and `tools/split_patch`, while the hash-returning functions support efficient downstream queries.

## Risks
The interface does not communicate that generated maintainer entries may be empty placeholders. Consumers need to know whether they are using curated or naive data.

## Test/Build Signals
Build-time validation covers the contract, while practical validation depends on the correctness of metadata files handled by consuming tools.
