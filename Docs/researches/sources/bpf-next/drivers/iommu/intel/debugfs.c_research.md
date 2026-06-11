# Research: sources/bpf-next/drivers/iommu/intel/debugfs.c

Source group: `group-002050-7aa4a58bb072`
Grouped report: `Docs/researches/groups/group-002050-7aa4a58bb072_research.md`

## `sources/bpf-next/drivers/iommu/intel/debugfs.c`

Purpose: debugfs exposure for Intel VT-d runtime state. It dumps raw IOMMU registers, root/context/PASID translation structures, per-device domain page tables, queued invalidation contents, interrupt-remapping tables, and latency instrumentation. This is diagnostic code, not policy code.

Important symbols/configuration:
- `iommu_regs_32[]` / `iommu_regs_64[]`: curated register lists used by `iommu_regset_show()`.
- `struct tbl_walk`: transient state threaded through table walkers and `seq_file->private`.
- `dmar_translation_struct_show()`, `domain_translation_struct_show()`: dump root/context/PASID/page-table state; scalable mode is detected via `DMAR_RTADDR_REG & DMA_RTADDR_SMT`.
- `pgtable_walk_level()`: recursive walk of VT-d second-stage page tables using `dma_pte_present()` / `dma_pte_superpage()`.
- `invalidation_queue_show()` and `ir_translation_struct_show()` are gated by hardware capability bits; interrupt-remap dump is additionally under `CONFIG_IRQ_REMAP`.
- `dmar_perf_latency_write()`: control plane for latency counters; accepts `0..3` to disable or enable specific invalidation latency classes.

Dependencies:
- Linux debugfs/seq_file APIs and PCI helpers.
- Intel VT-d structures/helpers from `iommu.h`, `pasid.h`, `perf.h`.
- Global IOMMU iteration macros and lock discipline from the core driver.
- Uses `phys_to_virt()` on VT-d tables, so it assumes the driver’s page-table memory is directly kernel accessible.

Integration role:
- Initialized by `intel_iommu_debugfs_init()`.
- Per-device and per-`{device,pasid}` directories are created/removed by `intel_iommu_debugfs_create_dev[_pasid]()` and corresponding remove helpers, tying this file to probe/attach/PASID lifecycle in `iommu.c`.

Risks:
- Debug walks race conceptually with page-table teardown/unmap; comments explicitly note unmap races are not fully solved.
- Several dumps rely on current hardware mode/capability bits and raw table format; mismatches would produce misleading diagnostics.
- `m->private` is repurposed during table walking, so callers must keep sequencing strict.

Study notes:
- Good map of how legacy versus scalable mode diverge in root/context/PASID layout.
- `domain_translation_struct_show()` is the best entry point for understanding how context entries and PASID entries are decoded into a page-table root.
- Latency debugfs hooks connect directly to queued invalidation timing support from `perf.h`.
