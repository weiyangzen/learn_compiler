# Research: sources/bpf-next/drivers/gpu/drm/vc4/vc4_fence.c

Source group: `group-001819-f5ae85451402`
Grouped report: `Docs/researches/groups/group-001819-f5ae85451402_research.md`

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_fence.c`
- **Purpose:** Defines the minimal DMA-fence ops for VC4 GPU job completion tracking.
- **Important symbols/config:** `vc4_fence_signaled()` compares `vc4->finished_seqno` against the fence seqno. Driver/timeline names are fixed as `"vc4"` and `"vc4-v3d"`.
- **Dependencies:** `struct vc4_fence` from `vc4_drv.h`, generic DMA-fence API, and the job sequencing maintained in `vc4_gem.c`/IRQ code.
- **Integration role:** These ops back the per-submit fence created in `vc4_queue_submit()`, enabling dma-resv integration and syncobj export.
- **Risks:** Very small surface area, but correctness depends entirely on external updates to `finished_seqno`.
- **Study notes:** Best understood together with `vc4_queue_submit()` and completion handling in `vc4_gem.c`.
