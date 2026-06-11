# Research: sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cudbg_entity.h

Source group: `group-002432-dd1cae791caa`
Grouped report: `Docs/researches/groups/group-002432-dd1cae791caa_research.md`

## `sources/bpf-next/drivers/net/ethernet/chelsio/cxgb4/cudbg_entity.h`
- Defines the on-dump payload schemas for CUDBG entities: mailbox logs, CIM queue config, PM stats, indirect-register buffers, memory layout info, TCAM dumps, queue-descriptor dumps, VPD data, and multiple versioned records.
- Important symbols include `CUDBG_ENTITY_SIGNATURE`, `cudbg_region[]`, `struct cudbg_meminfo`, `struct cudbg_tid_info_region_rev1`, `struct cudbg_mps_tcam`, `struct cudbg_ulptx_la`, `struct cudbg_qdesc_entry/info`, and the `enum cudbg_qdesc_qtype`.
- Integration role: this is the dump ABI between collectors and dump consumers. Risks/study notes: many structures depend on external hardware macros and exact field layout; flexible-array payloads and version headers must stay synchronized with readers, or dumps become unreadable.
