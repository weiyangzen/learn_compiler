# Chunk Research: chunk_9e68a4c47972_0001

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_offset.h`
Line range: 1-2474

## Scope

This chunk is the first 2474 lines of the DPCS 4.2.0 register offset header. It contains the AMD copyright/license block, the opening include guard `_dpcs_4_2_0_OFFSET_HEADER`, and 2376 preprocessor constants. There is no executable C code, function body, type definition, or runtime branch in this range.

The constants split into two main address spaces:

- `reg*` MMIO offsets paired with `reg*_BASE_IDX` segment selectors. In this chunk there are 549 direct register offset macros and 549 matching base-index macros, all using base index `2`.
- `ixDPCSSYS_CR0_*` indirect CR offsets for the DPCS CR0 internal address map. In this chunk there are 1277 `ix*` constants, starting at `ixDPCSSYS_CR0_SUP_DIG_IDCODE_LO` and ending at `ixDPCSSYS_CR0_RAWAONLANE0_DIG_RX_PHSADJ_LIN`.

## APIs And Macro Surface

This file exposes compile-time register-address names, not functions. The API is the naming convention consumed by display-core register-list macros:

- `regDPCSSYS_CR{0..4}_DPCSSYS_CR_ADDR` and `regDPCSSYS_CR{0..4}_DPCSSYS_CR_DATA` expose the indirect CR address/data ports for five DPCS instances.
- `regPWRSEQ{0..1}_*` exposes panel power sequencing, GPIO power sequencing, and backlight PWM registers.
- `regRDPCSTX{0..4}_*` exposes five replicated RDPCS transmitter blocks, including control, clock, interrupt, PLL update, CR address/data, SRAM, scratch/spare, PHY control, PHY fuse, DP-alt-mode, debug, and override registers.
- `regDC_*`, `regDCIO_*`, `regUNIPHY*_*`, `regDC_GPIO_*`, `regPHY_AUX_CNTL`, and `regAUXI2C_PAD_ALL_PWR_OK` expose DCIO common, GPIO/DDC/HPD/AUX, pinstrap, soft-reset, and UNIPHY reserved/control offsets.
- `ixDPCSSYS_CR0_*` exposes the internal CR0 indirect map: supervisor digital and analog registers, MPLLA/MPLLB and SSC controls, RTUNE status/configuration, per-lane digital/analog TX/RX controls for lanes 0-3, raw common registers, raw lane registers, interrupt/status/override controls, and the beginning of always-on raw lane registers.

The major address blocks in this chunk are:

- Lines 26-65: five `dpcssys_dpcssys_cr{0..4}_dispdec` address/data port blocks.
- Lines 66-133: two `dpcssys_pwrseq{0..1}_dispdec_pwrseq_dispdec` panel/backlight power sequence blocks.
- Lines 134-563: five `dpcssys_dpcs0_rdpcstx{0..4}_dispdec` RDPCS transmitter MMIO blocks.
- Lines 564-609: `dpcssys_dcio_dcio_dispdec` common DCIO block.
- Lines 610-715: `dpcssys_dcio_dcio_chip_dispdec` chip-level GPIO/DDC/HPD/AUX block.
- Lines 716-1195: four `dpcssys_dcio_dcio_uniphy{1..4}_dispdec` reserved UNIPHY macro-control ranges.
- Lines 1196-2474: start of `dpcssys_cr0_rdpcstxcrind`, the CR0 indirect DPCS PHY map.

## Control Flow

There is no runtime control flow in this chunk. Its compile-time flow is:

1. The include guard begins at lines 21-22.
2. The compiler/preprocessor imports constant macros into the including translation unit.
3. Consumer macros concatenate names such as `reg ## block ## id ## _ ## reg_name` and `reg ## block ## id ## _ ## reg_name ## _BASE_IDX` to build register-table initializers.
4. Runtime display code later uses those initialized addresses through the DC register helper layer, not by executing anything in this header.

The visible direct include site is `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`, which includes this header together with `dpcs_4_2_0_sh_mask.h`. That resource file defines helper macros such as `SR`, `SRI`, and `SRII` that add `BASE(reg*_BASE_IDX)` to `reg*` offsets and then place the final addresses into static register tables.

## State And Hardware Surface

All state represented here is external hardware state. The header does not allocate storage and does not mutate driver state. It names hardware registers that control or observe:

- DPCS CR indirect access: per-instance CR address/data windows at `0x2934/0x2935`, `0x2a0c/0x2a0d`, `0x2ae4/0x2ae5`, `0x2bbc/0x2bbd`, and `0x2c94/0x2c95`.
- Panel and backlight power sequencing: GPIO enable/control/mask/output, panel power sequence control/state/delays/reference dividers, PWM control/period/lock, and spare registers for two power-sequencer instances.
- RDPCS transmitter state: FIFO control, clocks, interrupt masks, PLL update data, indirect PHY CR access, SRAM control, scratch/spare registers, PHY control registers `0..17`, fuse registers, DP alt mode control/disable/ack paths, debug config, and PLL update override address/data.
- DCIO common state: generic registers, reference clock control, UNIPHY link/channel crossbar control for A-E, write-command delay, pinstraps, intercept state, PWM frame-start selection, genlock/swaplock pad control, and soft reset.
- DCIO chip GPIO/AUX state: generic GPIO, DDC1-DDC5, DDCVGA, genlock, HPD, PWRSEQ GPIO enables, pad strength, AUX controls, RX enable, pull-up enable, and AUX/I2C pad power.
- CR0 internal PHY state: MPLLA/MPLLB controls, supervisor analog controls, RTUNE calibration/status, lane TX/RX override and ASIC path registers, TX and RX power control, CDR/VCO calibration, RX adaptation, status counters, analog TX/RX control and measurement registers, raw common registers, raw lane FSM/IRQ/PMA/PCS controls, and always-on lane calibration registers.

The repeated RDPCSTX MMIO blocks follow a consistent instance stride in the decoded register addresses:

- RDPCSTX0 starts around `0x2930`.
- RDPCSTX1 starts around `0x2a08`.
- RDPCSTX2 starts around `0x2ae0`.
- RDPCSTX3 starts around `0x2bb8`.
- RDPCSTX4 starts around `0x2c90`.

The CR0 `ix*` address map has a different structure: supervisor registers occupy low offsets, lane-local regions are arranged around `0x1000`, `0x1100`, `0x1200`, and `0x1300`, raw common starts around `0x2000`, raw lane regions start around `0x3000`, `0x3100`, `0x3200`, and `0x3300`, and always-on raw lane registers begin at `0x4000`.

## Dependencies

Primary dependencies visible from this chunk:

- The include guard must be closed later in the file, outside this chunk.
- Field shifts and masks are not defined in this offset range; they are supplied by the paired `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h` and by local display headers that use `LE_SF(...)`.
- `dcn31_resource.c` includes this offset header and uses `BASE(reg*_BASE_IDX) + reg*` through `SR`, `SRI`, and `SRII`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn31/dcn31_dio_link_encoder.h` defines `DPCS_DCN31_REG_LIST(id)`, which consumes many `regRDPCSTX{id}_*` names from this chunk through `SRI(...)`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/hpo/dcn31/dcn31_hpo_dp_link_encoder.h` defines `DCN3_1_RDPCSTX_REG_LIST(id)`, which consumes `regRDPCSTX{id}_RDPCSTX_PHY_CNTL6`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/dio/dcn20/dcn20_link_encoder.h` defines `UNIPHY_DCN2_REG_LIST(id)`, which consumes UNIPHY-style register names; this chunk provides some DCIO/UNIPHY offsets, while other required names may come from other generated headers.

The header is also included by nearby DCN31-family resource files in the repository, including DCN314, DCN315, and DCN316 resource code. The macro namespace is therefore shared across multiple ASIC resource initializers, not only one translation unit.

## Risks

- Register offset drift is high impact. These constants are hardware ABI values; an incorrect offset can silently target the wrong MMIO register and break link training, PHY control, AUX/DDC/HPD behavior, power sequencing, or DP alt-mode handling.
- The `BASE_IDX` pairing is part of the address calculation contract. All direct registers in this chunk use base index `2`; changing either the offset or the base index independently would corrupt generated register-table addresses.
- The file relies on token-paste naming conventions. A small rename, missing instance number, or mismatch between `regRDPCSTX{id}_...` and consumer macros such as `SRI(..., RDPCSTX, id)` produces compile-time failures or, worse, use of an unintended macro if a similarly named alias exists.
- Some address values intentionally overlap across address-block views. For example, DPCSSYS CR address/data ports share numeric offsets with RDPCS TX CR address/data windows for the corresponding instance, and UNIPHY reserved ranges overlap the same decoded address region as RDPCSTX instance ranges. These are likely different generated names for related hardware views, but automated deduplication or naive "duplicate offset" cleanup would be unsafe.
- The chunk starts the include guard but does not contain the closing `#endif`; syntax balance depends on later chunks.
- The CR-indirect `ix*` values are not MMIO addresses by themselves. Treating them like `reg*` values would bypass the required CR address/data access path.
- The chunk ends in the middle of the CR0 indirect map, so any analysis of the full CR0/CR1/CR2/CR3/CR4 indirect register families is incomplete here.

## Unresolved Cross-Chunk References

- The closing include guard and trailing compatibility/alias definitions are outside this chunk.
- Later lines of `dpcs_4_2_0_offset.h` likely continue the CR0 indirect map after `ixDPCSSYS_CR0_RAWAONLANE0_DIG_RX_PHSADJ_LIN`, then define additional CR instance maps or aliases. Those are not visible here.
- The paired shift/mask definitions in `dpcs_4_2_0_sh_mask.h` are needed to understand bit-level semantics for fields such as `RDPCS_PHY_DPALT_DP4`, `RDPCS_PHY_DPALT_DISABLE`, `RDPCS_TX_FIFO_*`, PLL settings, lane request/ack/reset fields, and interrupt masks.
- Consumer behavior for indirect CR access is outside this chunk. The `ixDPCSSYS_CR0_*` constants require code that writes CR address ports and reads/writes CR data ports; that access sequence is not defined here.
- Some consumer macros referenced by resource files require register names not present in this line range, such as `regRDPCSPIPE*` and some DIG/SYMCLK names. Those must be resolved in later chunks of this file or other included generated offset headers.
