# Research: sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_rq.c

Source group: `group-002442-17ff89554b52`
Grouped report: `Docs/researches/groups/group-002442-17ff89554b52_research.md`

## `sources/bpf-next/drivers/net/ethernet/cisco/enic/vnic_rq.c`
Purpose: generic receive queue object implementation: ring allocation, software buffer bookkeeping blocks, init/enable/disable/clean primitives.
Important symbols/configuration: `vnic_rq_alloc_bufs()` builds circular `vnic_rq_buf` lists over block allocations. `vnic_rq_alloc_with_type()` hooks MMIO control, disables queue, allocates DMA ring, then allocates software buffers. `vnic_rq_init_start()` programs ring base/size, CQ binding, error interrupt registers, fetch/posted indices, and aligns `to_use`/`to_clean` with hardware fetch index. `vnic_rq_disable()` intentionally disables twice to work around stale mini-cache descriptors. `vnic_rq_clean()` frees all buffers, re-syncs with current `fetch_index`, rewrites `posted_index`, and rewrites `enable=0`.
Dependencies/integration: used by ENIC RX allocation and by generic cleanup/fill helpers in `vnic_rq.h`.
Risks: disable sequence is hardware-quirk sensitive. Software buffer block topology depends on correct `desc_count`. Surprise-removal handling only special-cases `fetch_index == 0xFFFFFFFF`.
Study notes: this layer is hardware-generic within the Cisco vNIC family; ENIC-specific page-pool semantics live above it.
