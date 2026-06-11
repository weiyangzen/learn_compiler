# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cudbg_if.h

Source group: `group-002432-dd1cae791caa`
Grouped report: `Docs/researches/groups/group-002432-dd1cae791caa_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cudbg_if.h`
- Public CUDBG interface header defining error/status codes, debug-entity IDs, and the `struct cudbg_init` execution context passed into collectors.
- Key items are `CUDBG_MAJOR_VERSION`/`CUDBG_MINOR_VERSION`, `enum cudbg_dbg_entity_type`, the compression/workspace fields in `cudbg_init`, and `cudbg_mbytes_to_bytes()`.
- Integration role: stable front door for collector dispatch and dump header versioning. Study note: entity IDs here are used as indexes into entity-header tables elsewhere, so enum stability matters.
