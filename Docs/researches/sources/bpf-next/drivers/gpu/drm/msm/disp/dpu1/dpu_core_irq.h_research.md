# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_core_irq.h

Source group: `group-001713-882c719091fa`
Grouped report: `Docs/researches/groups/group-001713-882c719091fa_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/dpu1/dpu_core_irq.h`
Purpose: public header for core DPU IRQ lifecycle, dispatch, callback registration, and debugfs exposure.

Important symbols/configuration: declares install/uninstall hooks, top-level handler `dpu_core_irq`, register read helper `dpu_core_irq_read`, per-IRQ callback register/unregister functions, and `dpu_debugfs_core_irq_init`.

Dependencies: pulls in `dpu_kms.h` and `dpu_hw_interrupts.h`; types rely on `struct msm_kms`, `struct dpu_kms`, `irqreturn_t`, and `struct dentry`.

Integration role: provides the interrupt abstraction layer used by encoders and other blocks to wait on named interrupt indices rather than wiring registers directly.

Risks: API suggests dynamic callback registration by IRQ index, so lifetime and unregister ordering are important; header alone does not reveal locking or callback context guarantees.

Study notes: keep this in mind while reading encoder wait paths, which use `dpu_core_irq_read` and IRQ indices from the catalog headers.
