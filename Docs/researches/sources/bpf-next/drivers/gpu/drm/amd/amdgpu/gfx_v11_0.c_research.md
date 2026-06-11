# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c

Source group: `group-001338-54e8422d92cb`
Grouped report: `Docs/researches/groups/group-001338-54e8422d92cb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v11_0.c`
Purpose: primary AMDGPU GFX11 IP block implementation covering firmware loading, queue/ring setup, RLC/IMU init, MQD programming, interrupts, reset, clock/power gating, cleaner shader enablement, and register dump/debug support.

Important symbols/configuration:
- Firmware declarations: many `MODULE_FIRMWARE(...)` entries for `pfp`, `me`, `mec`, `rlc`, `toc`, and multiple IP revisions.
- Core exported object: `const struct amdgpu_ip_block_version gfx_v11_0_ip_block`.
- Major function tables:
  - `gfx_v11_0_ip_funcs`
  - `gfx_v11_0_ring_funcs_gfx`
  - `gfx_v11_0_ring_funcs_compute`
  - `gfx_v11_0_ring_funcs_kiq`
  - `gfx_v11_0_rlc_funcs`
  - IRQ source function tables
- Key feature paths:
  - Firmware load modes: `AMDGPU_FW_LOAD_DIRECT`, `..._PSP`, `..._RLC_BACKDOOR_AUTO`
  - RS64 vs legacy CP firmware handling via `adev->gfx.rs64_enable`
  - Cleaner shader enablement in `gfx_v11_0_sw_init`
  - User queue enablement gated by firmware versions
- Important fixed sizes/constants:
  - `GFX11_NUM_GFX_RINGS`, `GFX11_MEC_HPD_SIZE`
  - MQD shadow / workarea sizes
  - golden register tables for selected IP revisions

Dependencies:
- Deeply tied to AMDGPU core (`amdgpu.h`, `amdgpu_gfx.h`, PSP/SMU/MES/userqueue helpers).
- Hardware register headers such as `gc_11_0_0_offset.h`, `*_sh_mask.h`, `irqsrcs_gfx_11_0_0.h`.
- Clear-state data from `clearstate_gfx11.h`.
- Cleaner shader blob from `gfx_v11_0_cleaner_shader.h`.
- RAS specialization hook from `gfx_v11_0_3.h`.

Integration role:
- This is the GFX11 backend for the AMDGPU IP-block framework: early/sw/hw init, suspend/resume, ring ops, interrupt handling, queue reset, and power-management hooks are all wired here.
- It bridges multiple subsystems: firmware/PSP, MES, ring scheduler, VM/GART, RAS, doorbells, sysfs, and debug/IP dump.

Risks:
- Firmware-version gating is extensive and revision-specific; wrong thresholds can silently disable features or break bring-up.
- Multiple firmware load paths and RS64/non-RS64 branches duplicate logic, increasing divergence risk.
- Reset flows are complex: soft reset, queue reset, MES reset, pipe reset fallback, and SR-IOV exceptions all behave differently.
- Raw packet emission helpers (`PACKET3_*`) are ABI-critical; size fields in ring function tables must stay in sync with emitted command streams.
- Register programming depends on exact IP version cases throughout; unsupported revisions often `BUG()` or default to minimal behavior.
- Cleaner shader enablement is security/sanitization relevant; wrong shader selection or size would affect post-queue cleanup.

Study notes:
- Good reading order is: `gfx_v11_0_early_init` -> `gfx_v11_0_init_microcode` -> `gfx_v11_0_sw_init` -> `gfx_v11_0_hw_init` -> `gfx_v11_0_cp_resume`.
- The file has three recurring themes:
  - firmware staging/loading,
  - queue/ring/MQD lifecycle,
  - low-level command emission and reset/interrupt handling.
- The ring emit helpers and MQD initializers are the most ABI-sensitive parts.
- `gfx_v11_0_wait_for_rlc_autoload_complete` is a central convergence point for autoloaded firmware and cache programming.
- `gfx_v11_0_sw_init` is the main policy hub for per-IP-version feature enablement.
