# Research: sources/bpf-next/drivers/bus/mhi/ep/internal.h

Source group: `group-001077-4c09f40a1199`
Grouped report: `Docs/researches/groups/group-001077-4c09f40a1199_research.md`

## `sources/bpf-next/drivers/bus/mhi/ep/internal.h`
- Purpose: private endpoint-core header. It defines endpoint MMIO offsets, interrupt register layout, internal ring/channel structs, and internal function prototypes.
- Important symbols: endpoint register aliases (`EP_MHICTRL`, `CHDB_LOWER_n()`), `struct mhi_ep_ring`, `struct mhi_ep_chan`, `enum mhi_ep_ring_type`, prototypes for ring/MMIO/state helpers.
- Dependencies/integration: layers endpoint-specific addressing and software structures on top of shared `../common.h` definitions.
- Risks/study notes: `mhi_ep_ring` is the key runtime object: it tracks cached host-ring content, DB offsets, interrupt moderation work, and started state. Many workers in `main.c` assume these fields are valid once `mhi_ep_ring_start()` has run.
