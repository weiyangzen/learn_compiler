# Research: sources/bpf-next/drivers/scsi/snic/vnic_wq.h

Source group: `group-003280-37178b026c63`
Grouped report: `Docs/researches/groups/group-003280-37178b026c63_research.md`

## `sources/bpf-next/drivers/scsi/snic/vnic_wq.h`
- Purpose: declares the vNIC work-queue control block, software buffer metadata, queue container, sizing macros, inline post/service routines, and public API.
- Important symbols: `struct vnic_wq_ctrl` is the MMIO register map; `struct vnic_wq_buf` tracks one descriptor plus OS buffer/DMA metadata; `struct vnic_wq` owns ring state and buffer blocks; `svnic_wq_post()` advances producer state and writes `posted_index`; `svnic_wq_service()` consumes completions up to a `completed_index`.
- Dependencies: includes `vnic_dev.h` and `vnic_cq.h`; relies on `DIV_ROUND_UP`, `wmb()`, and CQ descriptor type `struct cq_desc`.
- Integration role: this is the core queue API used by producer code to populate descriptors and by completion code to walk returned buffers.
- Risks: `VNIC_WQ_BUF_BLKS_NEEDED` is defined twice identically, which is harmless but sloppy; `svnic_wq_desc_used()` subtracts an extra 1, so the ring intentionally leaves one slot unused; `svnic_wq_post()` decrements availability without local bounds checks.
- Study notes: the `wmb()` before updating `posted_index` is the critical ordering guarantee for DMA-visible descriptors.
