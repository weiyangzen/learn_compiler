# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_interrupts.c

Source group: `group-001714-946fd1bd6a4b`
Grouped report: `Docs/researches/groups/group-001714-946fd1bd6a4b_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_hw_interrupts.c`
Implements the shared DPU interrupt controller abstraction: generation-specific interrupt-register maps, top-level IRQ handler, enable/disable/read helpers, callback registration, and debugfs accounting. The critical integration pieces are `dpu_core_irq_register_callback()`/`unregister_callback()`, `dpu_core_irq()`, and `dpu_hw_intr_init()` choosing legacy/7xxx/13xx tables from catalog version; risks are hard single-callback-per-IRQ enforcement, lock-sensitive RMW of cached enable masks, and precise mapping between abstract IRQ indices and register/bit positions.
