# Research: sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_g2d.c

Source group: `group-001639-a26d435c5694`
Grouped report: `Docs/researches/groups/group-001639-a26d435c5694_research.md`

## `sources/bpf-next/drivers/gpu/drm/exynos/exynos_drm_g2d.c`
- Userspace-facing 2D accelerator driver: accepts command lists through IOCTLs, validates register writes, maps GEM or pinned userptr buffers to DMA addresses, queues jobs on a software runqueue, and completes them via IRQ-driven DMA command-list execution.
- Key symbols are `struct g2d_data`, `struct g2d_cmdlist_node`, `struct g2d_runqueue_node`, `exynos_g2d_set_cmdlist_ioctl()`, `exynos_g2d_exec_ioctl()`, `g2d_map_cmdlist_gem()`, `g2d_runqueue_worker()`, and the runtime-PM/IRQ path around `g2d_dma_start()`.
- Risks/study notes: `exynos_g2d_set_cmdlist_ioctl()` allocates a cmdlist node before checking `cmd_nr/cmd_buf_nr` limits and returns early without releasing it; `g2d_init_cmdlist()` allocates `node` but never stores it in `g2d->cmdlist_node`, so `g2d_fini_cmdlist()` cannot free that array; the file is security-sensitive because it validates userspace-provided register scripts and pinned user memory.
