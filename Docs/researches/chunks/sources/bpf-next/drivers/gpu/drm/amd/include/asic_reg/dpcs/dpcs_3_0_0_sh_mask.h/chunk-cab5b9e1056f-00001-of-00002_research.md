## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_0_0_sh_mask.h`

Partial generated-style AMDGPU register bitfield header for DPCS 3.0.0 display/PHY blocks. It defines preprocessor constants only: `*_SHIFT` bit positions and `*_MASK` values for MMIO register fields. There are no functions, types, includes, or executable logic in the visible chunk.

Important symbol groups:
- Include guard: `_dpcs_3_0_0_SH_MASK_HEADER`.
- `DPCSTXn_DPCSTX_*` blocks for TX clock, TX control, CBUS, interrupt control, PLL update address/data, and debug config for transmitters `0..3`.
- `RDPCSTXn_RDPCSTX_*` blocks for repeated receiver/display PHY-side controls: FIFO, clocks, interrupts, PLL update, CR address/data, SRAM power, scratch/spare, DP Alt Mode controls, PHY controls `CNTL0..14`, PHY fuses, and RX load values.
- `DPCSSYS_CRn_DPCSSYS_CR_ADDR/DATA` provides CR address/data field definitions for channels `0..2` in the visible chunk.
- Field naming convention is stable: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.

Dependencies and integration role:
- Intended to be consumed by AMD DRM display driver code together with corresponding register-offset headers. The macros provide ABI-critical hardware bit encodings used for read/modify/write programming of DPCS registers.
- The file has no direct dependency beyond the C preprocessor, but downstream code likely depends on exact macro names and numeric values.
- Repeated `DPCSTX0..3` and `RDPCSTX0..3` definitions suggest per-link/per-instance hardware programming paths can share logic by selecting the appropriate register namespace.

Risk notes:
- Values are hardware contract data; changing a mask or shift can silently misprogram clocks, resets, interrupts, PLLs, PHY lanes, DP Alt Mode gating, or SRAM power state.
- Several fields are handshake/status-like, e.g. `*_CLOCK_ON`, `*_UPDATE_PENDING`, `*_ACK`, `*_STABLE`, `*_BLOCKED`; callers must distinguish writable controls from status bits.
- Some names contain duplicated suffixes such as `DPCS_REG_FIFO_ERROR_MASK_MASK`, because the field name itself ends in `MASK`; automated tooling should preserve exact names.
- The chunk is truncated mid-definition at `RDPCSTX3_RDPCSTX_DPALT_CONTROL_REG__RDPCS_ALLOW_DRIVER_ACCESS__SHIFT`, so the file cannot be considered complete from this view.

Study notes:
- Treat this as generated register metadata, not handwritten driver logic.
- Best way to read it is by hardware block: basic TX control first, then RDPCS FIFO/clock/interrupt, then PHY lane controls, PLL programming, fuse calibration, and DP Alt Mode access controls.
- Multi-bit masks reveal field widths: for example FIFO delay fields, PLL fractional numerator/denominator fields, lane rate/width fields, and EQ/fuse calibration values.
