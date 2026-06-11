# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v12_0.c

Source group: `group-001355-f762c2e90cac`
Grouped report: `Docs/researches/groups/group-001355-f762c2e90cac_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v12_0.c`
Purpose: PSP v12 backend for Renoir/Green Sardine era parts, covering microcode init, bootloader sysdrv/sOS loading, ring operations, and mode1 reset.

Important symbols/configuration: microcode init only loads ASD and TA, then disables secure display except on Renoir APUs. Bootloader sysdrv/sOS loads use raw command values `1 << 16` and `2 << 16` rather than named `PSP_BL__*` enums. Mode1 reset waits for ready on `C2PMSG_64`, sends `GFX_CTRL_CMD_ID_MODE1_RST`, then verifies completion via `C2PMSG_33`.

Dependencies/integration: uses generic PSP helpers but is simpler than v11/v13. `psp_funcs` exposes no memory-training or USB-PD hooks.

Risks/study notes: mixing raw bootloader command encodings with named enums elsewhere makes comparison harder. Ring creation lacks the extra `mdelay(20)` used in many sibling backends, so timing assumptions differ here.
