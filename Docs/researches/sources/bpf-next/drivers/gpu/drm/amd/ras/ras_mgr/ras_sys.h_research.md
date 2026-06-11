# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/ras_sys.h

Source group: `group-001608-bce0a60e4778`
Grouped report: `Docs/researches/groups/group-001608-bce0a60e4778_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/ras_mgr/ras_sys.h`
Purpose: low-level AMDGPU-specific support macros/utilities used by rascore and manager code.

Important symbols/configuration:
- Logging wrappers `RAS_DEV_ERR/WARN/INFO/DBG` route through `dev_*` when a device is available, else `printk`.
- MMIO helper macros `RAS_DEV_RREG32_SOC15` / `RAS_DEV_WREG32_SOC15`.
- Instance/mask translation helpers `RAS_GET_INST` and `RAS_GET_MASK`.
- Small wrappers around radix-tree deletion and `wait_event_interruptible_timeout`.
- Exports `amdgpu_ras_sys_fn`.

Dependencies:
- Includes kernel print/mempool headers and `amdgpu.h`.

Integration role:
- Common portability layer for rascore code compiled inside the AMDGPU driver.

Risks:
- Macros cast `device`/`dev` to `struct amdgpu_device *`; misuse with wrong pointer types would be unsafe.
- MMIO helpers assume SOC15 layout conventions.

Study notes:
- This header is foundational infrastructure for the new rascore codebase.
