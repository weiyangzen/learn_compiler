## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.c`

This chunk wires GFX9-specific function tables and hardware capability setup into the AMDGPU core. It covers compute/KIQ ring operation descriptors, IRQ source registration, RLC/GDS per-IP-version initialization, CU bitmap probing, and final `amdgpu_ip_block_version` registration for the GFX block.

- **Important symbols/configuration**
  - `gfx_v9_0_ring_funcs_compute` and `gfx_v9_0_ring_funcs_kiq` populate `struct amdgpu_ring_funcs` with GFX9 packet layout, pointer accessors, fence/IB emission hooks, register wait/write helpers, reset behavior, and precomputed `emit_frame_size` budgets.
  - `gfx_v9_0_set_ring_funcs()` assigns those vtables into `adev->gfx.{kiq,gfx_ring,sw_gfx_ring,compute_ring}` based on ring counts and `adev->gfx.mcbp`.
  - `gfx_v9_0_*_irq_funcs` plus `gfx_v9_0_set_irq_funcs()` bind IRQ source objects to handlers for EOP, privileged register faults, bad opcode faults, privileged instruction faults, and CP ECC errors.
  - `gfx_v9_0_set_rlc_funcs()` selects `adev->gfx.rlc.funcs` only for enumerated GC IP versions via `amdgpu_ip_version()` / `IP_VERSION(...)`.
  - `gfx_v9_0_set_gds_init()` hardcodes per-ASIC `gds_size` and `gds_compute_max_wave_id`, then sets common `gws_size = 64` and `oa_size = 16`.
  - `gfx_v9_0_set_user_cu_inactive_bitmap()`, `gfx_v9_0_get_cu_active_bitmap()`, and `gfx_v9_0_get_cu_info()` read/write shader-array CU disable state through SOC15 registers and fill `struct amdgpu_cu_info`.

- **Dependencies and integration role**
  - Relies on AMDGPU core types and helpers: `amdgpu_device`, `amdgpu_ring_funcs`, `amdgpu_irq_src_funcs`, `amdgpu_ip_block_version`, `amdgpu_gfx_select_se_sh`, `amdgpu_gfx_parse_disable_cu`, `amdgpu_gfx_create_bitmask`, `amdgpu_ring_generic_pad_ib`.
  - Uses SOC15 register access macros and register field masks/shifts such as `RREG32_SOC15`, `WREG32_SOC15`, `mmGC_USER_SHADER_ARRAY_CONFIG`, `mmCC_GC_SHADER_ARRAY_CONFIG`, and related `__MASK` / `__SHIFT` constants.
  - Integration point is mostly table-driven: higher AMDGPU layers call into these function tables rather than directly into chip-specific code.

- **Risks / sharp edges**
  - `emit_frame_size` values are hand-maintained sums tied to specific emission helpers; drift between helper implementations and these constants would corrupt ring space accounting.
  - Version gating is explicit and sparse. New or unlisted `GC_HWIP` revisions may silently fall through to defaults or miss `rlc.funcs` assignment.
  - `gfx_v9_0_get_cu_info()` depends on a fixed 4x4 bitmap storage model and includes an Arcturus compatibility remap (`i % 4`, `j + i / 4`); this is fragile if future SE/SH layouts exceed those assumptions.
  - CU probing temporarily programs user inactive-CU state while iterating hardware blocks. The mutex and final `amdgpu_gfx_select_se_sh(..., 0xffffffff, ...)` reset are critical; missed restoration elsewhere would make this pattern risky.
  - `gfx_v9_0_set_user_cu_inactive_bitmap()` ignores zero bitmaps, so “clear all user-disabled CUs” semantics must be handled outside this helper.

- **Study notes**
  - Read this chunk as “registration glue”: most behavior is in previously defined helpers like `gfx_v9_0_ring_emit_*`, while this code declares which helpers apply to which engine.
  - The IP-version switches are effectively the hardware support matrix for GFX9 variants visible in this file.
  - `gfx_v9_0_get_cu_info()` is the most stateful logic here; it combines firmware/user disable masks with hardware register state to derive active CU topology exposed to the rest of the driver.
