# Research: sources/bpf-next/drivers/md/dm-vdo/indexer/indexer.h

Source group: `group-002087-5c6436b24533`
Grouped report: `Docs/researches/groups/group-002087-5c6436b24533_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/indexer/indexer.h`
- Purpose: public UDS API and shared core types: requests, parameters, stats, request/session enums, callback types, and simple condition-variable wrappers.
- Important symbols/config: request types (`UDS_UPDATE/QUERY/POST/...`), open modes (`UDS_CREATE/LOAD/NO_REBUILD`), record sizes, memory-config constants, `struct uds_request` with its `internal` group, and the top-level API functions.
- Integration/risk: this header defines ABI-shaping structures used across the indexer. `struct uds_request` mixes public and internal fields in one object, so callers must respect the contract not to touch `internal`; packed enums and fixed-size record structs matter for wire/storage-adjacent code.
