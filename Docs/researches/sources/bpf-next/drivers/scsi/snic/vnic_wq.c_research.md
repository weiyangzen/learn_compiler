# Research: sources/bpf-next/drivers/scsi/snic/vnic_wq.c

Source group: `group-003280-37178b026c63`
Grouped report: `Docs/researches/groups/group-003280-37178b026c63_research.md`

## `sources/bpf-next/drivers/scsi/snic/vnic_wq.c`
- Purpose: implements vNIC work queue allocation, initialization, enable/disable, and cleanup.
- Important symbols: `vnic_wq_get_ctrl()` resolves MMIO control რეს; `vnic_wq_alloc_ring()` delegates descriptor-ring allocation; `vnic_wq_alloc_bufs()` builds a linked ring of `vnic_wq_buf` metadata; `svnic_wq_alloc()`, `vnic_wq_devcmd2_alloc()`, `vnic_wq_init_start()`, `svnic_wq_enable()`, `svnic_wq_disable()`, and `svnic_wq_clean()` form the lifecycle API.
- Dependencies: `vnic_dev.h` for resource/ring helpers, `vnic_wq.h` for queue definitions, kernel allocators and delays; uses `RES_TYPE_WQ` and `RES_TYPE_DEVCMD2`.
- Integration role: bridges abstract device resources to an operational descriptor queue by mapping control registers, allocating DMA rings, and resetting software ownership state to match hardware indices.
- Risks: `vnic_wq_alloc_bufs()` allocates block-by-block and returns early on failure without freeing earlier blocks unless caller unwinds; `svnic_wq_disable()` polls only 100 microseconds total; logic assumes descriptor count fits the block-linking scheme; `BUG_ON(ioread32(&wq->ctrl->enable))` in `svnic_wq_clean()` can hard-stop the kernel if misused.
- Study notes: `vnic_wq_init_start()` recomputes `to_use`/`to_clean` from `fetch_index`, so restart paths can resume mid-ring; queue memory base is ORed with `VNIC_PADDR_TARGET`, indicating hardware address tagging.
