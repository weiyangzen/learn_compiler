# Research: sources/bpf-next/drivers/net/fddi/skfp/h/sba_def.h

Source group: `group-002678-603c0eb6bab1`
Grouped report: `Docs/researches/groups/group-002678-603c0eb6bab1_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/h/sba_def.h`
- Purpose/integration: constant pool for SBA/ESS RAF semantics, allocation limits, defaults, and full-SBA state values.
- Important symbols/deps: `MAX_PAYLOAD`, `PRIMARY_RING`, `DEFAULT_OV`, RAF input codes, and, under `SBA`, allocator/session state constants like `SBA_ACTIVE`, `SBA_DENIED`, `MAX_SESSIONS`, `TX_CHANGE`.
- Risks/study notes: ESS uses a subset even when `SBA` is disabled, especially payload/overhead limits and default overhead; some names are legacy and loosely typed (`OK`, `NOT_OK`, `ZERO`), so callers should inspect usage sites rather than infer strong semantics.
