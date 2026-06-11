# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu.h

Source group: `group-001318-b3a22dfc9c36`
Grouped report: `Docs/researches/groups/group-001318-b3a22dfc9c36_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu.h`
Purpose: central internal header for the AMDGPU driver. It aggregates subsystem headers, module parameters, core structs, macros, inline helpers, reset enums, and function declarations.

Important symbols/configuration:
- Global module parameters: dozens of `extern` tunables such as `amdgpu_gpu_recovery`, `amdgpu_reset_method`, `amdgpu_mes_log_enable`, `amdgpu_user_queue`, `amdgpu_ras_enable`.
- Core enums/structs:
  - `enum amd_reset_method`
  - `struct amdgpu_asic_funcs`
  - `struct amdgpu_device`
  - `struct amdgpu_fpriv`, `struct amdgpu_wb`, `struct amdgpu_clock`, `struct amdgpu_uma_carveout_info`, etc.
- Register access macros: `RREG32`, `WREG32`, PCIe/SMC/UVD variants, `REG_SET_FIELD`, `REG_GET_FIELD`.
- Reset/init helpers: `amdgpu_device_pre_asic_reset`, `amdgpu_do_asic_reset`, `amdgpu_set_init_level`, `amdgpu_ip_version`.
- Inline conversion helpers: `drm_to_adev`, `adev_to_drm`, `amdgpu_ttm_adev`, `amdgpu_is_multi_aid`.

Dependencies/integration:
- Includes nearly every major AMDGPU subsystem header plus Linux/DRM/TTM/KFD interfaces.
- `struct amdgpu_device` is the driver’s master object, embedding almost every IP block (`gmc`, `gfx`, `sdma`, `psp`, `ras`, `aca`, `kfd`, display, etc.).
- Many files in this manifest consume fields defined here:
  - `aldebaran.c` uses reset, firmware, IP block, XGMI, RAS, `aid_mask`
  - `amdgpu_aca.c` uses `adev->aca`, `adev->cper`, debug flags
  - `amdgpu_acp.c` uses `adev->acp`
  - `amdgpu_acpi.c` uses ACPI, display, PM, flags
  - `amdgpu_amdkfd.c` uses KFD, doorbell, GFX/SDMA/VM manager state

Risks:
- Extremely high coupling and rebuild surface.
- Many public fields expose internal state directly instead of via accessors, making lifecycle/order bugs easier.
- Macro-heavy register access layer can obscure callsites and typing.

Study notes:
- Read `struct amdgpu_device` as the canonical map of driver-owned state.
- `enum amd_reset_method` comments are important: they explain semantic differences between MODE1/MODE2/BACO/PCI reset paths.
- `amdgpu_ip_version()` masks off low 8 bits; callers that need full subrevision must use `amdgpu_ip_version_full()`.
