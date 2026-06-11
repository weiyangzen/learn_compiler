# Research: sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_ptp.h

Source group: `group-002392-d5ff1b573a81`
Grouped report: `Docs/researches/groups/group-002392-d5ff1b573a81_research.md`

## `sources/bpf-next/drivers/net/ethernet/aquantia/atlantic/aq_ptp.h`
- Purpose: public PTP API plus compile-time stubs when PTP support is unavailable.
- Important symbols/config: reserved ring indices `PTP_8TC_RING_IDX`, `PTP_4TC_RING_IDX`, `PTP_HWST_RING_IDX`; `aq_ptp_ring_idx`; exported lifecycle, TX, hwtstamp, ring-stat, and link-change helpers; non-PTP inline fallbacks.
- Dependencies/integration: used by NIC, ring, and hardware code to detect and route PTP traffic and resources.
- Risks/study notes: ring-index constants encode ABI-like assumptions about TC layout and available hardware queues; fallback stubs make PTP call sites compile cleanly, so runtime behavior depends heavily on `CONFIG_PTP_1588_CLOCK`.
