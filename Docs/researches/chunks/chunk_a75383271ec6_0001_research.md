# Chunk Research: chunk_a75383271ec6_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_0_0_sh_mask.h`  
Line range: 1-2379

## Scope and Purpose

This chunk is the first 2379 lines of a generated AMDGPU ASIC register shift/mask header for DPCS 2.0.0. It begins with the MIT-style AMD copyright/license and the header guard `_dpcs_2_0_0_SH_MASK_HEADER`, then declares C preprocessor constants used by driver code to extract, compose, and update bitfields in DPCS and RDPCS hardware registers.

The chunk contains no functions, structs, enums, includes, inline helpers, or executable statements. Its public surface is entirely `#define` macros with names ending in `__SHIFT` or `_MASK`, grouped by commented hardware address blocks and register names. In this chunk there are 2162 `#define` statements: 1082 shift constants and 1079 mask constants by direct count, plus the header guard define.

## APIs and Exports

The exported API is a large set of preprocessor constants following this naming pattern:

- `<REGISTER>__<FIELD>__SHIFT`: the bit offset for a hardware register field.
- `<REGISTER>__<FIELD>_MASK`: the bit mask for that field, usually with an `L` suffix.

These macros are consumed indirectly by AMDGPU register access code, usually alongside companion register-address headers and common bitfield helpers such as shift/mask extraction or register update macros in the wider DRM/AMDGPU tree. This chunk itself does not define register addresses; it defines field positions and masks for addresses defined elsewhere.

Major exported groups visible in this chunk:

- `DPCSTX0_*`, `DPCSTX1_*`, `DPCSTX2_*`, and partial `DPCSTX3_*` display-port transmitter control fields.
- `RDPCSTX0_*`, `RDPCSTX1_*`, `RDPCSTX2_*`, and partial `RDPCSTX3_*` routed/retimer DPCS transmitter and PHY fields.
- `DPCSSYS_CR0_*`, `DPCSSYS_CR1_*`, and `DPCSSYS_CR2_*` CR address/data fields.

The repeated DPCSTX register families include:

- `DPCSTX_TX_CLOCK_CNTL`: symbol clock gating, enable, and clock-on status bits.
- `DPCSTX_TX_CNTL`: PLL update request/pending, data swap/order, FIFO enable/start/read delay, and TX soft reset fields.
- `DPCSTX_CBUS_CNTL`: CBUS write command delay and CBUS soft reset.
- `DPCSTX_INTERRUPT_CNTL`: register FIFO overflow/error clear, lane FIFO errors, TX error clear, and interrupt mask fields.
- `DPCSTX_PLL_UPDATE_ADDR` and `DPCSTX_PLL_UPDATE_DATA`: PLL update address/data fields.
- `DPCSTX_DEBUG_CONFIG`: debug enable, debug clock selection, CBUS disable, and test-debug write enable fields.

The repeated RDPCSTX register families include:

- `RDPCSTX_CNTL`: CBUS/SRAM reset, lane FIFO enables, FIFO start/read delay, CR/non-DPALT register block enable, DPALT block status, and TX soft reset.
- `RDPCSTX_CLOCK_CNTL`: external reference clock, per-lane and shared `SYMCLK_DIV2`, SRAM clock gating/enable/status, and SRAM clock bypass.
- `RDPCSTX_INTERRUPT_CONTROL`: register FIFO overflow, DPALT toggles, lane FIFO errors, clear bits, and mask bits.
- `RDPCS_TX_CR_ADDR` and `RDPCS_TX_CR_DATA`: 16-bit CR register address/data fields.
- `RDPCS_TX_SRAM_CNTL`, `RDPCSTX_MEM_POWER_CTRL`, and `RDPCSTX_MEM_POWER_CTRL2`: SRAM and memory power/fuse control fields.
- `RDPCSTX_DEBUG_CONFIG`: RDPCS debug selection and debug counter fields.
- `RDPCSTX_PHY_CNTL0` through `RDPCSTX_PHY_CNTL14`: PHY reset, HDMI mode, ref-range, tuning, lane reset/disable/ready/request/ack state, termination, inversion, rate/width/detect-RX, P-state/MPLL enable, DPALT state, reference-clock control, MPLLB fractional/SSC/divider/calibration controls.
- `RDPCSTX_PHY_FUSE0` through `RDPCSTX_PHY_FUSE3`: per-lane equalization fuses and PLL/DCO fuse fields.
- `RDPCSTX_PHY_RX_LD_VAL`: RX reference/VCO load values.
- `RDPCSTX_DMCU_DPALT_PHY_CNTL3` and `RDPCSTX_DMCU_DPALT_PHY_CNTL6`: reserved DMCU/DPALT mirrors of lane PHY control fields.
- `RDPCSTX_DPALT_CONTROL_REG`: driver access permission/block status and spare DPALT control bits.

## Control Flow

There is no runtime control flow in this chunk. The effective "flow" is compile-time text inclusion:

1. A C/C++ translation unit includes this header, directly or through AMDGPU ASIC register aggregation headers.
2. The preprocessor exposes the field macros under the header guard.
3. Driver code uses the macros to shift, mask, test, or update hardware register values.

The order is still meaningful for humans and generators: each address block groups macros for a register instance, and each register comment is followed by all visible `__SHIFT` macros and corresponding `_MASK` macros. The chunk repeats the same register-layout schema across DPCS transmitter instances 0, 1, 2, and the beginning of 3.

## State and Data Model

This file models hardware state as 32-bit register bitfields. Important state categories visible in this chunk:

- Clock state: symbol clock gating/enables/status, divided symbol clocks, external reference clock, SRAM clock enable/status, PLL/MPLL clock/divider controls.
- Reset state: TX soft reset, CBUS reset, SRAM reset, PHY reset, lane reset, DP power-gating reset.
- FIFO and data path state: FIFO lane enables, FIFO start/read delay, data swap/order inversion, lane data enable.
- Interrupt/error state: FIFO overflow, per-lane FIFO error, error clear bits, interrupt mask bits, DPALT toggle clear/mask bits.
- PHY lane state: four-lane reset/disable/clock-ready/data-enable/request/ack fields, lane termination, inversion, bypass equalization, high-protection, low-power detect, rate, width, detect-RX request/result.
- Power and fuse state: SRAM memory power controls, fuse RM/custom RM, life-min SRAM disable, PHY equalization fuses, MPLLB fuse controls, DCO tuning/range.
- DPALT/access state: alternate-DP lane state, disable/ack, driver access permission, access blocked status, DMCU reserved control mirrors.

The data model is repetitive by instance:

- DPCSTX0/RDPCSTX0 and CR0 are complete in this chunk.
- DPCSTX1/RDPCSTX1 and CR1 are complete in this chunk.
- DPCSTX2/RDPCSTX2 and CR2 are complete in this chunk.
- DPCSTX3 is complete for its simple DPCSTX block, but RDPCSTX3 is only partially present through the first mask of `RDPCSTX3_RDPCSTX_PHY_CNTL11`.

## Dependencies and Integration Points

Direct in-file dependencies are minimal: there are no `#include` directives and no references to types or functions. The header depends on consumers including it in a context where these macro names do not collide and where the companion DPCS register address definitions are available.

Likely external integration points:

- AMDGPU Display Core / DRM register access paths that program DPCS/RDPCS DisplayPort transmitter PHYs.
- Companion generated headers in the same `asic_reg/dpcs` family, especially register address headers for DPCS 2.0.0.
- Generic bitfield helper macros that expect a pair of `__SHIFT` and `_MASK` constants.
- Hardware documentation or generator inputs that define the authoritative register layout.

Because values are plain preprocessor constants, there is no compile-time type checking. Consumers must pass the matching register-address macro and field-mask macro together.

## Risks and Edge Cases

- Generated-header drift is the main risk. A wrong shift/mask silently produces incorrect MMIO bit operations and can affect clocks, resets, PHY bring-up, interrupts, or power state.
- Repeated layouts across instances make copy/paste or generator bugs hard to spot. Instance prefixes differ while most field names and values remain identical.
- Some fields have names ending in `MASK_MASK`, such as interrupt mask bitfields. This is consistent with a field named `..._MASK`, but it is visually easy to confuse with the macro suffix `_MASK`.
- The file provides masks but no field widths as named values; width is implied by the mask. Callers must avoid writing values wider than the masked field.
- Hardware status and control bits share naming patterns. For example `*_REQ`, `*_ACK`, `*_CLOCK_ON`, `*_RESULT`, and `*_STABLE` are status/handshake-like fields, while reset/enable fields are controls. The header does not encode access direction or volatility.
- `RDPCSTX3_RDPCSTX_PHY_CNTL11` is split by the chunk boundary. This chunk includes all shifts and only `RDPCS_PHY_DP_MPLLB_MULTIPLIER_MASK`; the remaining masks are outside this chunk.

## Unresolved Cross-Chunk References

- The header guard opened in this chunk is not closed within lines 1-2379. The final `#endif` is in a later chunk.
- Lines after 2379 continue `RDPCSTX3_RDPCSTX_PHY_CNTL11` with masks for `RDPCS_PHY_HDMI_MPLLB_HDMI_DIV`, `RDPCS_PHY_DP_REF_CLK_MPLLB_DIV`, and `RDPCS_PHY_HDMI_MPLLB_HDMI_PIXEL_CLK_DIV`.
- The rest of the RDPCSTX3 PHY block is outside this chunk, including `PHY_CNTL12`, `PHY_CNTL13`, `PHY_CNTL14`, PHY fuse registers, RX load values, DMCU DPALT reserved mirrors, and DPALT access control.
- Later chunks likely continue with additional DPCS/RDPCS instances or other DPCS system blocks beyond instance 3; whole-file research must confirm the complete instance set and whether any layouts diverge from the repeated schema summarized here.
- The companion address-definition header is not part of this chunk, so exact MMIO addresses and register offsets remain unresolved.
