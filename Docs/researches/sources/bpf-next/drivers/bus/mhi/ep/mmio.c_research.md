# Research: sources/bpf-next/drivers/bus/mhi/ep/mmio.c

Source group: `group-001077-4c09f40a1199`
Grouped report: `Docs/researches/groups/group-001077-4c09f40a1199_research.md`

## `sources/bpf-next/drivers/bus/mhi/ep/mmio.c`
- Purpose: endpoint-side MMIO accessor and interrupt-control layer.
- Important symbols: `mhi_ep_mmio_read/write/masked_*()`, interrupt mask helpers, `mhi_ep_mmio_get_*_base()`, `mhi_ep_mmio_get_db()`, `mhi_ep_mmio_init()`, `mhi_ep_mmio_reset()`.
- Dependencies/integration: called by endpoint core and ring code to discover host-programmed context bases, doorbells, and controller state.
- Risks/study notes: interrupt mask semantics are unusual: writing `1` enables and `0` disables. The file maintains software copies of channel interrupt masks/status in `mhi_cntrl->chdb[]`; later interrupt processing depends on those cached masks matching hardware writes.
