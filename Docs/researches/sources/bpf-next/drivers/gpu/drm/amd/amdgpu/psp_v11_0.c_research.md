# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v11_0.c

Source group: `group-001355-f762c2e90cac`
Grouped report: `Docs/researches/groups/group-001355-f762c2e90cac_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/psp_v11_0.c`
Purpose: fuller PSP v11 backend covering microcode selection, bootloader loading, ring management, memory training, USB-PD firmware operations, and wait/health helpers.

Important symbols/configuration: `psp_v11_0_init_microcode()` switches on MP0 IP versions and chooses among `sos`, `asd`, `ta`, and `toc` loading, with several families forcing secure-display size to zero. `psp_v11_0_wait_for_bootloader()` and `psp_v11_wait_for_tos_unload()` handle reset/S3/S4 paths; `psp_v11_0_memory_training()` performs long/short training orchestration and preserves the bottom of visible VRAM during long training. USB-PD flows use `C2PMSG_35/36`, `GFX_CMD_USB_PD_USE_LFB`, and a 240-second polling limit.

Dependencies/integration: depends heavily on generic PSP bootloader commands (`PSP_BL__*`), `amdgpu_device_vram_access`, `drm_dev_enter`, and SR-IOV detection. The exported `psp_funcs` is one of the richer implementations in this subset.

Risks/study notes: a lot of logic is hardware-state sensitive and timeout based; failures can stem from stale sign-of-life registers, visible VRAM assumptions, or SR-IOV mailbox differences. The bootloader load helper early-outs if sOS is alive, so reload semantics are intentionally minimal.
