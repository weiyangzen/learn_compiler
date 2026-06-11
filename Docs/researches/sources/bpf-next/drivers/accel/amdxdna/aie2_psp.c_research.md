# Research: sources/bpf-next/drivers/accel/amdxdna/aie2_psp.c

Source group: `group-000977-057a1d9d1ad2`
Grouped report: `Docs/researches/groups/group-000977-057a1d9d1ad2_research.md`

## `sources/bpf-next/drivers/accel/amdxdna/aie2_psp.c`
- Purpose: minimal PSP firmware loader/launcher for validating and starting NPU firmware through PSP register mailboxes.
- Key symbols/config: `psp_exec()` writes command/arg regs and polls `PSP_STATUS_READY`; `aie2_psp_start()` performs `PSP_VALIDATE` then `PSP_START`; `aie2_psp_stop()` sends `PSP_RELEASE_TMR`; `aie2m_psp_create()` allocates/aligned firmware buffer and records physical address.
- Dependencies/integration: relies on `psp_config` register mappings supplied by `aie2_init()`, uses DRM-managed allocations, and is called from `aie2_hw_start()/aie2_hw_stop()`.
- Risks/study notes: firmware buffer uses `virt_to_phys()` on a DRMM allocation with manual alignment padding; error handling collapses firmware response codes to `-EIO`, so deeper fault attribution requires register tracing.
