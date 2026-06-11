# Research: sources/bpf-next/drivers/crypto/hisilicon/sgl.c

Source group: `group-001236-3c02ba9bd5c1`
Grouped report: `Docs/researches/groups/group-001236-3c02ba9bd5c1_research.md`

## `sources/bpf-next/drivers/crypto/hisilicon/sgl.c`
Purpose: shared helper layer for allocating, populating, and clearing HiSilicon hardware scatter-gather lists used by SEC/ZIP offload paths.

Important symbols/configuration: `struct hisi_acc_hw_sgl` is the DMA-visible chain format; `struct hisi_acc_sgl_pool` owns preallocated coherent blocks; exported APIs are `hisi_acc_create_sgl_pool()`, `hisi_acc_free_sgl_pool()`, `hisi_acc_sg_buf_map_to_hw_sgl()`, and `hisi_acc_sg_buf_unmap()`.

Dependencies: DMA mapping, scatterlist helpers, and the common QM/accelerator headers. The pool sizing math depends on `MAX_PAGE_ORDER`, `PAGE_SHIFT`, and the fixed alignment constant `HISI_ACC_SGL_ALIGN_SIZE`.

Integration role: SEC and ZIP use this file to convert Linux SG lists into device-specific SGL memory without rebuilding allocation logic per driver. It is a reusable transport primitive rather than an algorithm implementation.

Risks: this implementation only supports a single hardware SGL object per mapping and enforces a hard `sge_nr` ceiling from pool configuration. Pool block count is capped at `HISI_ACC_MEM_BLOCK_NR`, so large queue-depth or large-SGE configurations can fail at init time. Because `page_ctrl` stores `sg_virt(sgl)`, assumptions about scatterlist backing memory matter for debugging.

Study notes: focus on `hisi_acc_sg_buf_map_to_hw_sgl()` and the pool allocator. When reading SEC/ZIP request code, remember that their `req_id` indexes directly into this preallocated pool.
