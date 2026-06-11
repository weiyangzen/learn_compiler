## `sources/bpf-next/drivers/gpu/drm/msm/registers/adreno/a6xx.xml`

This chunk is an XML register database for Qualcomm Adreno A6xx/A7xx/A8xx GPU register definitions. It describes command, initialization, debug, power-domain controller, and miscellaneous register layouts used by generated register headers or tooling.

Purpose:
- Defines SP/HLSQ compute and graphics state registers, event initiator registers, bindless descriptor base registers, shared constants, debug bus controls, PDC registers, and CX miscellaneous fuse/status registers.
- Uses `variants` to separate A6XX, A7XX, A8XX, and forward-compatible register layouts.
- Encodes bitfields and typed fields so downstream code can generate masks, shifts, enum-typed helpers, and register names.

Important symbols/configuration:
- `SP_CS_NDRANGE_7`: A7XX+ compute local workgroup size fields `LOCALSIZEX/Y/Z`.
- `HLSQ_CS_BINDLESS_BASE` and `HLSQ_BINDLESS_BASE`: A6XX bindless descriptor base arrays, with 64-bit `DESCRIPTOR`, `DESC_SIZE`, and shifted address field.
- `SP_UPDATE_CNTL`: multiple variant-specific layouts:
  - A6XX includes stage state invalidation, UAV invalidation, shared const invalidation, and 5-bit bindless masks.
  - A7XX expands bindless masks to 8 bits.
  - A8XX only lists per-stage state bits in this chunk.
- `HLSQ_SHARED_CONSTS`: A6XX command register enabling shared constants, documented as Vulkan push-constant-related behavior.
- `CP_EVENT_START`, `CP_EVENT_END`, `CP_2D_EVENT_START`, `CP_2D_EVENT_END`: special event sequence markers with `STATE_ID`.
- `A6XX_PDC`: GPU power-domain controller/TCS command registers.
- `A6XX_CX_DBGC` and `A7XX_CX_DBGC`: debug bus selector/control registers; A7XX shifts `PING_BLK_SEL`.
- `A6XX_CX_MISC`: cache control, retention, slice enable, software fuse, and frequency limit status registers.

Dependencies:
- References externally defined types/enums such as `a6xx_bindless_descriptor_size`, `a6xx_const_ram_mode`, `a6xx_xs_const_config`, `a5xx_address_mode`, and `vgt_event_type`.
- Relies on the surrounding XML schema supporting `domain`, `reg32`, `reg64`, `array`, `bitfield`, `variants`, `usage`, `type`, `align`, `shr`, and `varset`.

Integration role:
- Serves as source data for register generation in the DRM MSM/Adreno stack.
- `usage="cmd"`, `usage="init"`, and `usage="rp_blit"` annotate registers likely used by command emission, initialization paths, or renderpass/blit support.
- Variant-specific duplicate names at different offsets allow common symbolic names while preserving generation-specific addresses.

Risks:
- Same register names appear with different offsets and layouts across variants; consumers must select the correct chip variant.
- Unknown registers such as `HLSQ_UNKNOWN_BE00`, `SP_UNKNOWN_0CE2`, etc. are intentionally incomplete and may encode undocumented hardware behavior.
- Bitfield differences in `SP_UPDATE_CNTL` and debug bus selectors are easy places for cross-generation bugs.
- Comments contain uncertainty, e.g. “I think only the low bit is actually used?” and “Don’t know if these are SP,” so these definitions should be treated as reverse-engineered rather than authoritative.

Study notes:
- Pay close attention to `variants`; the same symbolic register can mean different offsets or valid fields on A6XX vs A7XX/A8XX.
- The documented event sequence around `CP_EVENT_START/END` is important for understanding context rolls and event-triggered state updates.
- Shared constants are described in detail and appear tied to Vulkan push constants and `CP_LOAD_STATE6` behavior.
- Bindless base arrays use shifted addresses, so generated accessors must preserve address alignment semantics.
