# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v3_1.c

Source group: `group-001355-f762c2e90cac`
Grouped report: `Docs/researches/groups/group-001355-f762c2e90cac_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v3_1.c`
Purpose: older PSP v3.1 backend for Vega-era hardware, covering SOS/ASD microcode, bootloader sysdrv/sOS loading, ring lifecycle, interrupt-handler rerouting, SMU reload quirk, and mode1 reset.

Important symbols/configuration: `psp_v3_1_reroute_ih()` programs `IH_CLIENT_CFG_DATA` through `GFX_CTRL_CMD_ID_GBR_IH_SET` to reroute VMC and UMC interrupts before ring creation. SR-IOV uses a shadowed `ring_wptr`, and `psp_v3_1_smu_reload_quirk()` inspects `smnMP1_FIRMWARE_FLAGS` for `INTERRUPTS_ENABLED`. Mode1 reset waits on `C2PMSG_64`, triggers `GFX_CTRL_CMD_ID_MODE1_RST`, then checks `C2PMSG_33`.

Dependencies/integration: uses older MP 9.0 register headers and generic PSP helpers. It still exports a modern `psp_funcs` table, but the behavior is more generation-specific than later backends.

Risks/study notes: interrupt rerouting is side-effectful global setup, so failures there could look unrelated to ring bring-up. The file mixes named bootloader commands with direct mailbox value tests, reflecting older protocol conventions.
