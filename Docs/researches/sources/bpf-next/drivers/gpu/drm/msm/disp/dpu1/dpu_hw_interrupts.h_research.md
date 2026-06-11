# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_interrupts.h

Source group: `group-001714-946fd1bd6a4b`
Grouped report: `Docs/researches/groups/group-001714-946fd1bd6a4b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_interrupts.h`
Defines the interrupt namespace and storage model: interrupt register groups, `DPU_IRQ_IDX/REG/BIT` macros, per-IRQ callback/count entries, and the `dpu_hw_intr` container. Study notes: the rest of the display stack never uses raw register offsets directly, it uses these synthetic IRQ indices, so understanding this mapping is necessary to follow encoder IRQ setup.
