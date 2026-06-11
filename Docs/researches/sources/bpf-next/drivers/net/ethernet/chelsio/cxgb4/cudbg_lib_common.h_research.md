# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cudbg_lib_common.h

Source group: `group-002432-dd1cae791caa`
Grouped report: `Docs/researches/groups/group-002432-dd1cae791caa_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cudbg_lib_common.h`
- Defines common CUDBG dump-format headers and helper structs: the top-level `cudbg_hdr`, per-entity `cudbg_entity_hdr`, version header, transient buffer view, and error reporting record.
- Important constants are `CUDBG_SIGNATURE`, compression type enums, `CDUMP_MAX_COMP_BUF_SIZE`, and `CUDBG_CHUNK_SIZE`, which set the chunking policy for large reads and compressed writes.
- Integration role: shared metadata/ABI used by the dispatcher, collectors, and compression layer. Risks/study notes: `struct cudbg_hdr` uses bitfields for `dump_type` and `compress_type`, which is compact but makes binary layout/compiler assumptions part of the dump format.
