# Research: sources/bpf-next/include/rdma/ib_pma.h

Source group: `group-003842-83cfb21e1d25`
Grouped report: `Docs/researches/groups/group-003842-83cfb21e1d25_research.md`

## `sources/bpf-next/include/rdma/ib_pma.h`
Purpose: Performance Management Agent MAD definitions for port counters and sampling control/results. Important symbols: PMA class capability and attribute IDs, `struct ib_pma_mad`, `ib_pma_portsamplescontrol`, sample result structs, `ib_pma_portcounters`, `ib_pma_portcounters_ext`, and the `IB_PMA_SEL*` / `IB_PMA_SELX*` counter-select masks. Dependencies/integration: extends the generic MAD infrastructure from `ib_mad.h` for PMA-specific query/response payloads. Risks are packed layout correctness and bitfield encoding embedded in comments rather than typed helpers; study note: this header is mostly payload schema, so the key task is understanding which counters are 16/32/64-bit and how selectors gate validity.
