# Chunk Research: chunk_42e6fed7a3f0_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_0_0_sh_mask.h`  
Line range: 1-2377

## Scope and Role

This chunk is the first 2377 lines of an AMD DCN/DPCS 3.0.0 register shift-and-mask header. It is generated-style preprocessor data, not executable C code. The file exposes bit positions and masks for DPCS transmitter, RDPCS transmitter/PHY, and DPCSSYS CR bridge registers used by AMDGPU display code when building register field tables.

The visible range covers the MIT/SPDX header, the include guard, complete register field definitions for transmitter instances 0, 1, and 2, and most of transmitter instance 3. The chunk ends inside the `RDPCSTX3_RDPCSTX_DPALT_CONTROL_REG` definition: line 2377 contains only `RDPCS_ALLOW_DRIVER_ACCESS__SHIFT`; the remaining fields for that register begin after this chunk.

Within lines 1-2377 there are 2170 `#define` entries: one include-guard macro, 1085 `__SHIFT` constants, and 1084 `_MASK` constants. The shift/mask mismatch is caused by the chunk boundary cutting before the masks for `RDPCSTX3_RDPCSTX_DPALT_CONTROL_REG`.

## Visible APIs and Register Surface

- Header API shape: macros are named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Consumers typically pass these through AMD display register-helper macros such as `SE_SF`, `LE_SF`, `REG_GET`, and `REG_UPDATE`.
- `dpcssys_dpcs0_dpcstx0_dispdec`, `dpcstx1`, `dpcstx2`, and `dpcstx3` blocks define the DPCS transmitter-side fields for `DPCSTX*_DPCSTX_TX_CLOCK_CNTL`, `DPCSTX_TX_CNTL`, `DPCSTX_CBUS_CNTL`, `DPCSTX_INTERRUPT_CNTL`, `DPCSTX_PLL_UPDATE_ADDR`, and `DPCSTX_PLL_UPDATE_DATA`. Instance 0 additionally has `DPCSTX0_DPCSTX_DEBUG_CONFIG`.
- The DPCSTX fields cover symbol-clock gating/enables/status, PLL update request/pending and address/data payload, 10-bit data swap/order inversion, 18-bit order inversion, FIFO enable/start/read delay, soft reset, CBUS command delay/reset, and interrupt/fifo error status, clear, and mask bits.
- `dpcssys_dpcs0_rdpcstx0_dispdec`, `rdpcstx1`, `rdpcstx2`, and `rdpcstx3` blocks define RDPCS-side control, clock, interrupt, PLL update, CR address/data, SRAM, scratch/spare, PHY, fuse, DP Alt Mode, and reserved DMCU DPALT fields.
- Common RDPCS control fields include CBUS/SRAM/TX soft reset, per-lane TX FIFO enables, FIFO start, data mode select, FIFO read start delay, DPALT block status, CR register block enable, and non-DPALT register block enable.
- RDPCS clock fields expose external reference clock enable, per-lane TX clock enables, aggregate TX clock gate/enable/status, SRAM clock gate/enable/status, and SRAM clock bypass.
- RDPCS interrupt fields expose register FIFO overflow, DPALT disable/4-lane toggles, per-lane FIFO errors, clear bits, and interrupt mask bits.
- PHY control registers `PHY_CNTL0` through `PHY_CNTL14` cover reset and APB reset controls, test powerdown, HDMI mode, reference range/detect, TX vboost level, RTUNE handshake, SRAM init/load/bypass, PHY power gating and stable status, lane loopback, per-lane TX reset/disable/clock-ready/data-enable/request/ack, lane termination/inversion/equalization-bypass/HP protection, per-lane low-power/rate/width/receiver-detect fields, per-lane power state/MPLL enable, DPALT mode/disable/ack, DP reference clock controls, MPLLB fractional-N and spread-spectrum parameters, multipliers/dividers, clock state, force/calibration, and FRACN/PMIX enables.
- PHY fuse registers `PHY_FUSE0` through `PHY_FUSE3` expose per-lane EQ main/pre/post values and selected PLL/DCO calibration fields such as `MPLLB_V2I`, `MPLLB_FREQ_VCO`, `MPLLB_CP_INT`, `MPLLB_CP_PROP`, `DCO_FINETUNE`, and `DCO_RANGE`.
- `RDPCSTX*_RDPCSTX_DMCU_DPALT_PHY_CNTL3` and `DMCU_DPALT_PHY_CNTL6` mirror selected PHY control fields with `_RESERVED` names, indicating firmware/DMCU ownership or save/restore shadows for DP Alt Mode related state.
- `RDPCSTX*_RDPCSTX_DPALT_CONTROL_REG` exposes driver/DMCU access arbitration fields: `RDPCS_ALLOW_DRIVER_ACCESS`, `RDPCS_DRIVER_ACCESS_BLOCKED`, and `RDPCS_DPALT_CONTROL_SPARE`. In this chunk the full register is complete for instances 0-2 and incomplete for instance 3.
- `dpcssys_dpcssys_cr0_dispdec`, `cr1`, and `cr2` provide `DPCSSYS_CR*_DPCSSYS_CR_ADDR` and `DPCSSYS_CR*_DPCSSYS_CR_DATA` fields for indirect CR address/data access. `cr3` starts after this chunk.

## Control Flow

There is no runtime control flow in this header. The functional flow is created by including C files that pair these masks with the matching offset header:

1. A display component includes `dpcs/dpcs_3_0_0_offset.h` and `dpcs/dpcs_3_0_0_sh_mask.h`.
2. Local table macros map hardware register names to offsets and field names to shift/mask constants.
3. Register helper code uses the constants to pack or extract bitfields from MMIO register values.
4. Hardware-visible behavior depends on the sequence in the consuming driver code: clock enables are polled through status bits, reset bits gate PHY/CBUS/SRAM state, interrupt clear bits acknowledge events, and PLL/PHY programming fields control link bring-up and DP Alt Mode transitions.

The visible constants are therefore declarative, but many encode handshake or ordering-sensitive hardware protocols. Examples include update-request/update-pending pairs, request/ack fields for PHY TX lanes, stable/status fields for power domains and clocks, interrupt clear/mask pairs, and DPALT disable/ack/access-blocked fields.

## State Encoded in the Chunk

- The chunk encodes a 32-bit register layout model. Masks use `L`-suffixed hexadecimal constants and shifts are hexadecimal bit positions.
- Per-instance state is mostly replicated across DPCSTX/RDPCSTX instances 0-3. The replicated names make the register instance part of the macro name rather than a runtime parameter.
- Per-lane state is packed in repeated bit groups for TX lanes 0-3. For example, `PHY_CNTL3` uses byte-aligned groups for reset/disable/clock-ready/data-enable/request/ack fields, and `PHY_CNTL5` uses byte-aligned groups for low-power, rate, width, receiver-detect request, and receiver-detect result fields.
- Several fields are read/status oriented (`*_CLOCK_ON`, `*_STABLE`, `*_ACK`, `*_RESULT`, `*_PENDING`, `*_OVERFLOW`, `*_ERROR`, `*_BLOCKED`), while others are write/control oriented (`*_EN`, `*_RESET`, `*_CLR`, `*_MASK`, `*_REQ`, `*_FORCE`, `*_BYPASS`, `*_DISABLE`). The header does not itself declare access permissions, so consumers must know hardware semantics.
- The include guard `_dpcs_3_0_0_SH_MASK_HEADER` starts in this chunk, but the closing `#endif` is outside the chunk.

## Dependencies and Consumers

- This header depends on the matching register-offset file `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_0_0_offset.h`; masks alone do not identify MMIO addresses or base indices.
- It is included by DCN 3.0 display components such as `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn30/irq_service_dcn30.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn30/dcn30_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn301/dcn301_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn30/dcn30_clk_mgr.c`, and DCN30 GPIO factory/translate code.
- The actual field-table construction depends on AMD display helper macros in nearby display headers and sources. For example, later DCN link-encoder code uses `RDPCSTX_PHY_CNTL6` fields such as `RDPCS_PHY_DPALT_DISABLE` through `REG_GET`/`REG_UPDATE` patterns; this header provides the version-specific field constants for DCN 3.0.0 consumers.
- Comparable generated headers exist for adjacent DPCS versions (`dpcs_2_0_0_sh_mask.h`, `dpcs_2_1_0_sh_mask.h`, `dpcs_3_0_3_sh_mask.h`, `dpcs_4_2_0_sh_mask.h`, and others). They are not interchangeable because field presence and bit positions can differ by ASIC generation.
- The register names in this chunk must stay aligned with offset-header names such as `mmRDPCSTX3_RDPCSTX_DPALT_CONTROL_REG` and their base-index macros. A field macro without a matching register offset cannot be used by the standard register-list macros.

## Risks and Invariants

- Generated register headers are high-risk to edit manually. A one-bit shift or mask error can silently program the wrong hardware field, break display link training, mis-handle interrupts, or disturb PHY power/PLL sequencing.
- Macros with `_MASK_MASK` in their names are intentional for fields whose hardware field name ends in `_MASK`, such as `DPCS_TX_FIFO_ERROR_MASK`; they should not be normalized by string cleanup.
- Status, clear, enable, and mask fields share similar names but often have different access semantics. Treating a clear bit as a persistent control bit, or treating a status bit as writable, can cause lost interrupts or broken handshakes.
- The repeated instance layout invites copy/paste mistakes. Most instance 0-3 definitions are structurally identical, but instance 0 has `DPCSTX0_DPCSTX_DEBUG_CONFIG` visible in this chunk while later DPCSTX instances in the visible range do not.
- The chunk boundary leaves `RDPCSTX3_RDPCSTX_DPALT_CONTROL_REG` incomplete. Any automated consumer or report merge must include line 2378 and later before concluding that instance 3 has only `RDPCS_ALLOW_DRIVER_ACCESS`.
- Because the header is included by multiple DCN30 subsystems, changing a shared field can affect IRQ handling, clock management, resource construction, GPIO mapping, and link-encoder behavior even if only one local use site appears obvious.
- The constants are ASIC-version-specific. Borrowing a same-named field value from another DPCS version can compile while programming the wrong bit layout on DCN 3.0.0 hardware.

## Unresolved Cross-Chunk References

- Lines 2378 onward complete `RDPCSTX3_RDPCSTX_DPALT_CONTROL_REG` with `RDPCS_DRIVER_ACCESS_BLOCKED`, `RDPCS_DPALT_CONTROL_SPARE`, and all three masks.
- Later lines define `dpcssys_dpcssys_cr3_dispdec` and additional transmitter/RDPCS instances beginning with `DPCSTX4`, so this chunk does not cover the full DPCS 3.0.0 register surface.
- The closing include-guard `#endif` is outside this chunk.
- The source chunk does not show offset values, base indices, register table macros, or runtime users. Full behavior requires correlating this mask header with `dpcs_3_0_0_offset.h` and the DCN30 display code that includes both headers.
