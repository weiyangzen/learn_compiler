## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`

This chunk is a generated-style AMDGPU register bitfield header. It defines `#define` constants for register field shifts and masks in the DPCS/DCIO display hardware blocks for ASIC register set `dpcs_4_2_2`. There is no executable logic here; the file supplies compile-time constants used by driver code to compose, extract, and update MMIO register values.

Important symbol patterns:

- `*_SHIFT` constants give the bit offset of a field.
- `*_MASK` constants give the already-positioned bit mask, usually 32-bit with `L` suffix.
- Names encode hardware block, register, and field, for example `RDPCSTX4_RDPCSTX_PHY_CNTL6__RDPCS_PHY_DP_TX0_PSTATE_MASK`.
- The chunk covers repeated RDPCS TX PHY register layouts for `RDPCSTX3` and `RDPCSTX4`, then DCIO, GPIO, AUX/DDC/HPD, and part of `DCIO_UNIPHY1` reserved macro controls.

Major register groups visible:

- `RDPCSTX3_*` and `RDPCSTX4_*`: DisplayPort-related RDPCS transmitter controls. Fields cover soft reset, clock gating/enables, interrupt status/clear/mask bits, PLL update data/address override, SRAM power controls, PHY reset/power states, lane reset/disable/data enable/ack handshakes, lane inversion/termination, lane rate/width/detect, MPLL/SSC/FRACN programming, fuse-derived calibration fields, DPALT access/block controls, debug/OCLA selection, byte-order changes, and generic PHY buses.
- `DC_GENERICA`, `DC_GENERICB`, `DCIO_CLOCK_CNTL`, `DC_REF_CLK_CNTL`: DCIO generic clock/output selection and clock gating.
- `UNIPHYA` through `UNIPHYE` link and channel crossbar controls: channel inversion, power-sequence selection, and lane source mapping.
- `DCIO_SOFT_RESET`, `INTERCEPT_STATE`, `DC_PINSTRAPS`: reset/status/bootstrap-style display IO control fields.
- `DC_GPIO_*`: GPIO configuration for generic pins, DDC/AUX pins, HPD pins, genlock/swaplock pins, power sequencing, pad strength, pullup/receive enables, and AUX electrical tuning.
- `AUXI2C_PAD_ALL_PWR_OK`: per AUX/I2C PHY power-good status.
- `DCIO_UNIPHY1_UNIPHY_MACRO_CNTL_RESERVED*`: reserved full-register masks, truncated at the end of the provided chunk.

Dependencies and integration role:

- Intended to be included by AMD DRM display/ASIC code that already knows register addresses from companion headers. This file only defines field positions/masks, not addresses or accessors.
- Driver code likely combines these constants with register read-modify-write helpers to safely program hardware fields.
- The repeated `RDPCSTX3` and `RDPCSTX4` layouts indicate separate transmitter instances with mostly identical field maps but distinct macro names.

Risks:

- These constants are ABI/hardware-contract sensitive. A wrong mask or shift can silently program unrelated hardware bits.
- Several names contain doubled suffixes such as `*_MASK_MASK`, which are intentional naming artifacts for fields whose hardware field is itself called `*_MASK`; consumers must not “clean up” these names casually.
- Many fields are status/handshake bits (`*_ACK`, `*_CLK_RDY`, `*_PENDING`, `*_STABLE`) mixed with control bits, so call sites must respect read/write semantics from hardware documentation.
- The chunk begins and ends mid-file, so header guards, includes, full register coverage, and neighboring address definitions are not visible here.

Study notes:

- Treat this as generated register metadata, not hand-maintained business logic.
- When reading call sites, map usage as: register address from another header plus `FIELD_MASK`/`FIELD_SHIFT` from this header.
- The most safety-critical groups here are reset, clock, PLL/MPLL, DPALT access blocking, HPD/DDC/AUX GPIO control, and lane PHY power/state controls.
- For compiler/build research, this file mainly affects preprocessing scale and symbol availability; it contributes many macros but no objects, functions, types, or runtime code.
