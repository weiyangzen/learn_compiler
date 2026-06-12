# Chunk Research: chunk_9ec28c4a6c5d_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_1_0_sh_mask.h`
Line range: 2385-3430

## Scope

This chunk is the closing slice of the generated DPCS 2.1.0 shift/mask header used by AMD DCN 2.1 display link-encoder code. It is data-only C preprocessor content: no functions, structs, enums, inline helpers, or executable statements are defined here.

The range starts mid-register at the remaining `RDPCSTX3_RDPCSTX_PHY_CNTL3` mask lines for DP TX1-TX3 control bits, then covers the rest of the RDPCSTX3 register-field definitions, the CR3 indirect address/data fields, the full DPCSTX4/RDPCSTX4 field set, the CR4 indirect address/data fields, and the file's closing `#endif`.

Visible address-block headings include `dpcssys_dpcssys_cr3_dispdec`, `dpcssys_dpcs0_dpcstx4_dispdec`, `dpcssys_dpcs0_rdpcstx4_dispdec`, and `dpcssys_dpcssys_cr4_dispdec`.

## APIs And Data Defined

- The public API surface is 959 `#define` constants: 471 `__SHIFT` constants and 488 `_MASK` constants.
- Macro names follow the generated form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Shift constants encode bit positions. Mask constants encode the corresponding field bit ranges, usually as 32-bit hex values with an `L` suffix.
- The chunk exposes field definitions for RDPCSTX instance 3 and 4 plus DPCSTX4 and DPCSSYS CR3/CR4 register access fields. Token-pasting consumers rely on the exact register and field names.

Major visible register families include:

- `RDPCSTX3_RDPCSTX_PHY_CNTL3` tail masks for lane reset, disable, clock-ready, data-enable, request, and acknowledge bits.
- `RDPCSTX3_RDPCSTX_PHY_CNTL4` through `PHY_CNTL17`, covering per-lane termination/inversion, lane rate/width, DETRX request/result, lane P-state, MPLL enable, DP-alt-mode state, DP reference clock control, MPLLB fractional/SSC/divider/calibration controls, voltage-regulator bypass, generic bus fields, and OCLA debug mux selection.
- `RDPCSTX3_RDPCSTX_PHY_FUSE0` through `PHY_FUSE3`, covering lane EQ main/pre/post values, MPLLB analog trim fields, RX VREF, DCO tuning, VBOOST, and related PHY fuse fields.
- `RDPCSTX3_RDPCSTX_DMCU_DPALT_PHY_CNTL3` and `CNTL6`, which mirror DP-alt-mode lane and PHY-control handshakes as reserved DMCU-facing fields.
- `RDPCSTX3_RDPCSTX_DPALT_CONTROL_REG`, with allow/block driver access and spare fields.
- `DPCSSYS_CR3_DPCSSYS_CR_ADDR` and `DPCSSYS_CR3_DPCSSYS_CR_DATA`, both exposing 16-bit CR address/data fields.
- `DPCSTX4_DPCSTX_*`, covering TX clock gating, TX FIFO/PLL update controls, CBUS delay/reset, interrupt status/masks/clears, PLL update address/data, and debug configuration.
- `RDPCSTX4_RDPCSTX_*`, repeating the RDPCS control, clock, interrupt, PLL update, CR, SRAM, scratch/spare, PHY, fuse, DMCU DP-alt, DP-alt access-control, generic bus, and debug field definitions for instance 4.
- `DPCSSYS_CR4_DPCSSYS_CR_ADDR` and `DPCSSYS_CR4_DPCSSYS_CR_DATA`, again exposing 16-bit CR address/data fields.

## Control Flow

There is no runtime control flow in this chunk. These constants influence execution only when included by C code that expands register-table and field-table macros.

The typical consuming flow is:

1. `dcn21_resource.c` includes `dpcs_2_1_0_offset.h` and this `dpcs_2_1_0_sh_mask.h`.
2. DCN 2.x link-encoder macros such as `DPCS_DCN21_REG_LIST(id)` and `DPCS_DCN21_MASK_SH_LIST(mask_sh)` paste register and field tokens into offset, shift, and mask names.
3. Static register, shift, and mask tables are initialized for link encoders.
4. Runtime helpers such as `REG_GET` and `REG_UPDATE` use those tables to read or write DPCS/RDPCS MMIO fields.

Visible consumers in this tree include `dcn21_resource.c`, `dcn21_link_encoder.h`, and `dcn21_link_encoder.c`. For example, DP USB-C acquire/release logic reads or updates `RDPCSTX_PHY_CNTL6` fields such as `RDPCS_PHY_DPALT_DISABLE`, `RDPCS_PHY_DPALT_DISABLE_ACK`, and `RDPCS_PHY_DP_REF_CLK_EN`, which are defined for instance-specific register names in this header.

## State And Data Effects

- The chunk itself has no mutable program state and performs no reads or writes.
- Its constants are compile-time data used to address and update hardware bitfields.
- Hardware state reached through consumers includes DP lane reset/disable/ready/request/ack handshakes, lane width and rate, TX FIFO setup, symbol/reference clocks, DP-alt-mode ownership, MPLLB programming, spread-spectrum clocking, PHY fuse trim fields, CR indirect access, DMCU DP-alt coordination, SRAM/init controls, interrupt masks/status, and debug mux selection.
- Per-lane fields are packed regularly across 32-bit registers. Many TX0, TX1, TX2, and TX3 fields repeat in byte-sized lanes or 4-bit/6-bit groupings; incorrect shifts or masks can corrupt adjacent lanes.
- Instance suffixes are part of the hardware address contract. `RDPCSTX3_*` and `RDPCSTX4_*` generally expose the same logical fields for different transmitter instances, while `DPCSTX4_*` covers the non-RDPCS side of instance 4.

## Dependencies

- Direct include dependency: `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn21/dcn21_resource.c` includes this header and the matching `dpcs_2_1_0_offset.h`.
- Offset dependency: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_2_1_0_offset.h` supplies the register offsets paired with these field masks/shifts.
- Macro consumer dependency: `sources/linux/drivers/gpu/drm/amd/display/dc/dcn21/dcn21_link_encoder.h` extends DCN2 DPCS register and mask/shift lists with DCN2.1-specific RDPCS fields such as PHY fuse trims, DP-alt controls, and PHY control 15.
- Runtime dependency: `sources/linux/drivers/gpu/drm/amd/display/dc/dcn21/dcn21_link_encoder.c` uses register helpers over the tables built from these constants.
- Shared field-list dependency: `sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn10/dcn10_link_encoder.h` declares many generic DPCS/RDPCS field table members consumed by DCN2/DCN2.1 macro expansions.
- Related generated DPCS headers for nearby revisions, such as `dpcs_2_0_0_sh_mask.h`, `dpcs_2_0_3_sh_mask.h`, `dpcs_3_0_0_sh_mask.h`, and later DPCS 4.x headers, are comparison points but not substitutes for this ASIC-specific contract.

## Risks And Invariants

- Numeric fidelity is the main invariant. A wrong shift or mask can compile cleanly but update the wrong hardware bit or adjacent lane.
- Shift/mask pairing must remain exact. Token-pasting consumers expect both `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` for fields they list.
- The requested range starts in the middle of `RDPCSTX3_RDPCSTX_PHY_CNTL3`; earlier shifts and masks for TX0 and TX1 reset are outside this chunk. Chunk-local completeness checks must account for that boundary.
- The requested range ends at the header's closing `#endif`, so this slice is not a standalone header despite being the final source chunk.
- Repeated instance blocks are intentionally similar. Copy/paste or regeneration errors that mix `RDPCSTX3` and `RDPCSTX4` names can preserve field names and numeric masks while targeting the wrong transmitter instance.
- Several fields encode handshakes rather than pure configuration, including request/ack, disable/disable-ack, clock-ready, PLL update pending, interrupt clear, and driver-access blocked bits. Incorrect use by consumers can hang waits, lose interrupts, or transfer DP-alt ownership incorrectly.
- `*_RESERVED` DMCU DP-alt fields are still exported masks/shifts. Their reserved names should not be treated as permission to repurpose them without hardware documentation.
- Fields named with `MASK` as part of the hardware field, such as `DPCS_REG_FIFO_ERROR_MASK`, produce generated macro names ending in `_MASK_MASK`; validators must not mistake these for malformed names.

## Unresolved Cross-Chunk References

- Lines before 2385 contain the beginning of `RDPCSTX3_RDPCSTX_PHY_CNTL3` and the earlier DPCSTX/RDPCSTX instances. Full per-file analysis is needed to verify all instance 3 pairs and compare instance regularity.
- Runtime field-table expansion depends on macro definitions outside this chunk, including `LE_SF`, `SRI`, `DPCS_DCN2_MASK_SH_LIST`, and `DPCS_DCN2_REG_LIST`.
- Register offsets and base-index information are outside this chunk in `dpcs_2_1_0_offset.h`; this chunk alone cannot resolve absolute MMIO addresses.
- Hardware semantics for reserved bits, fuse trim encodings, lane rate/width enumerations, MPLLB divider values, and DP-alt ownership timing require external ASIC documentation or consuming code behavior.
- The authoritative generator or register database for `dpcs_2_1_0_sh_mask.h` is not visible here, so the source of repeated patterns, gaps, and per-revision differences remains external.
