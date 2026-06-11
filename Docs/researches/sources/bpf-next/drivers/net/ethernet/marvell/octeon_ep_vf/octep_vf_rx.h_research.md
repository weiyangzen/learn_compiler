# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_rx.h

Source group: `group-002532-45e1592fb558`
Grouped report: `Docs/researches/groups/group-002532-45e1592fb558_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_rx.h`
- Purpose: type/layout definitions for VF output queues, receive descriptors, hardware response headers, Rx offload flags, per-queue stats, and the in-memory `struct octep_vf_oq`.
- Important symbols: `struct octep_vf_oq_desc_hw` is a fixed 16-byte DMA descriptor; `struct octep_vf_oq_resp_hw`/`_ext` define the hardware-written per-buffer prefix; `struct octep_vf_rx_buffer` tracks `page` plus decoded length; `struct octep_vf_oq` carries ring indices, mapped registers, DMA ring pointers, refill accounting, and sizes.
- Dependencies/integration/risk: shared by queue setup and Rx fast path; depends on kernel DMA/page/network types and `static_assert` size checks to preserve ABI with hardware. Study notes: the header documents exactly where firmware metadata sits in the DMA buffer, and `max_single_buffer_size` in the C path is derived from these struct sizes.
