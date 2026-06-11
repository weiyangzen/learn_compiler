# Research: sources/bpf-next/drivers/dma/amd/ptdma/ptdma-dev.c

Source group: `group-001258-ba6b3f03d112`
Grouped report: `Docs/researches/groups/group-001258-ba6b3f03d112_research.md`

## `sources/bpf-next/drivers/dma/amd/ptdma/ptdma-dev.c`
- Purpose: core PTDMA single-queue hardware driver; it initializes the command queue, formats passthrough descriptors, submits them to hardware, handles IRQ completion/error status, and tears everything down in `pt_core_destroy()`.
- Dependencies/integration: owns the low-level queue registers and interrupts, then hands off higher-level DMAengine exposure to `pt_dmaengine_register()` and debugfs setup. Risks/study notes: `pt_error_codes` is indexed directly by hardware error code with no visible bounds check, and `FIELD_PREP(DWORD0_IOC, desc->dw0)` in `pt_core_execute_cmd()` looks suspicious because it uses the whole word as the field value rather than a literal bit payload.
