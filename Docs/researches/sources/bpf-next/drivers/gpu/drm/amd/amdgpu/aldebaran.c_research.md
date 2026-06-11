# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/aldebaran.c

Source group: `group-001318-b3a22dfc9c36`
Grouped report: `Docs/researches/groups/group-001318-b3a22dfc9c36_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/aldebaran.c`
Purpose: Aldebaran-specific GPU reset control, centered on MODE2 reset and XGMI-aware multi-device recovery.

Important symbols/configuration:
- `aldebaran_is_mode2_default`: defaults to MODE2 on MP1 `13.0.2` when XGMI-connected to CPU.
- `aldebaran_get_reset_handler`: resolves reset method, falling back to `amdgpu_asic_reset_method`.
- `aldebaran_get_ip_block_mask`: reset/suspend scope is mainly `GFX`, `SDMA`, and sometimes `IH`.
- MODE2 flow:
  - `aldebaran_mode2_prepare_hwcontext`
  - `aldebaran_mode2_perform_reset`
  - `aldebaran_mode2_restore_hwcontext`
  - low-level `aldebaran_mode2_reset`
- `aldebaran_async_reset` supports parallel workqueue dispatch for XGMI hives.
- Global handler table `aldebaran_rst_handlers` includes local MODE2 handler and `xgmi_reset_on_init_handler`.

Dependencies/integration:
- Uses core reset infrastructure from `amdgpu_reset.h` and `struct amdgpu_reset_control`.
- Interacts with power/firmware/IP subsystems:
  - SMU/DPM reset and reset-complete wait
  - PSP firmware reload with `psp_load_fw_list`
  - GFXHUB GART re-enable
  - RLC resume
  - RAS clear/resume and late init
  - XGMI topology update
  - IB ring tests as post-reset validation
- Stores control object in `adev->reset_cntl`; initialized/freed by `aldebaran_reset_init/fini`.

Risks:
- Restore sequence is stateful and order-dependent: common block, IH, GFXHUB, firmware, RLC, event wait, block resumes, late init.
- XGMI path takes locks on every device in `reset_device_list`; partial failures can leave mixed `asic_reset_res` states.
- `flush_work` waits on async resets after launching them in parallel; correctness depends on all devices sharing valid reset context/hive data.
- Only selected firmware types are reloaded; this is deliberate but narrow.

Study notes:
- This is a good reference for how AMDGPU’s reset framework is specialized per ASIC.
- The code distinguishes bare metal vs SR-IOV VF and single-node vs multi-node XGMI.
- `AMDGPU_INIT_LEVEL_RESET_RECOVERY` is used to gate partial reinitialization after reset.
