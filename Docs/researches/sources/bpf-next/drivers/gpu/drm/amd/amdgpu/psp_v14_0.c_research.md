# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v14_0.c

Source group: `group-001355-f762c2e90cac`
Grouped report: `Docs/researches/groups/group-001355-f762c2e90cac_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v14_0.c`
Purpose: PSP v14 backend with sOS/TOC microcode init, component bootloading, ring management, memory training, USB-PD support, and SPI ROM update support.

Important symbols/configuration: uses `regMPASP_SMN_*` registers rather than prior `regMP0_SMN_*` naming; `psp_v14_0_bootloader_load_dbg_drv()` maps `dbg_drv` to `PSP_BL__LOAD_HADDRV`, signaling a renamed PSP-side component. It also defines local mailbox constants for SPI update commands and reuses the familiar long/short memory training flow.

Dependencies/integration: structurally similar to the v13 backend but adapted to the MPASP register namespace and a slightly smaller function table. `psp_funcs` exposes `update_spirom` and `vbflash_stat` but not dump/reload/RAS helpers.

Risks/study notes: `psp_v14_0_exec_spi_cmd()` computes a special timeout path for update-image commands, but then immediately performs a second generic `psp_wait_for()` unconditionally; that double-wait pattern is notable when debugging perceived stalls. Like sibling files, logic is register-protocol heavy and hard to validate without hardware traces.
