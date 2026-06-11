# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_hw_error.c

Source group: `group-001838-c521ed12b5f3`
Grouped report: `Docs/researches/groups/group-001838-c521ed12b5f3_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_hw_error.c`
- Purpose: dGPU hardware-error IRQ handling and RAS accounting for GT, SOC, and CSC/GSC-related fault sources, including boot-time error processing.
- Important symbols/configuration: severity mapping from `enum hardware_error`; PVC-specific register decoding tables for GT/SOC error sources; `csc_hw_error_handler()` schedules survivability-mode enable on Battlemage CSC firmware errors; `gt_hw_error_handler()` and `soc_hw_error_handler()` decode/clear error registers and increment `xe_drm_ras` counters; `xe_hw_error_init()` sets up work and processes latent boot errors.
- Dependencies/integration: tied to platform MMIO error registers, IRQ lock, survivability mode, RAS counters, and optional debug fault injection (`inject_csc_hw_error`).
- Risks: heavily platform-specific, especially PVC and Battlemage branches; handlers clear hardware status as they go, so ordering matters; CSC errors intentionally escalate to survivability mode because the device is considered unrecoverable.
