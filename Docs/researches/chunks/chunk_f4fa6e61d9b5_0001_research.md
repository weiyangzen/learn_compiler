# Chunk Research: chunk_f4fa6e61d9b5_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`  
Line range: 1-2485

## Scope And Purpose

This chunk is the opening 1-2485 line segment of the AMD DPCS 4.2.3 register offset header. It is a generated-style C preprocessor interface, not executable C code. Its job is to publish numeric register offsets and register-space indices for the display DPCS/DCIO hardware blocks used by the AMD display driver.

The file starts with the AMD permissive license and include guard `_dpcs_4_2_3_OFFSET_HEADER` at lines 1-26. The rest of this chunk contains macro declarations only. Within this range there are 2,374 `#define` entries: 1,118 `reg...` offset macros, 559 `_BASE_IDX` companion macros, and 1,255 `ix...` indirect CR-index macros. All `_BASE_IDX` macros visible in this chunk have value `2`.

## Public API Surface

The API exposed by this chunk is entirely preprocessor symbols:

- `regDPCSSYS_CR[0-4]_DPCSSYS_CR_ADDR` and `regDPCSSYS_CR[0-4]_DPCSSYS_CR_DATA` define MMIO register offsets for the DPCS CR indirect address/data windows at lines 30-67. These correspond to per-instance bases `0x0`, `0x360`, `0x6c0`, `0xa20`, and `0xd80`.
- `regPWRSEQ0_*` and `regPWRSEQ1_*` expose panel power sequencing and backlight PWM registers at lines 70-135, including GPIO enable/control/mask/data, panel power-sequence control/state/delays/ref-dividers, PWM control/period/lock, and spare registers.
- `regRDPCSTX[0-4]_*` expose repeated RDPCS transmitter register windows at lines 138-575. Each instance includes transmitter control, clock control, interrupt control, PLL update data, CR address/data, SRAM control, scratch/spare, debug, `PHY_CNTL0` through `PHY_CNTL17`, fuse registers, RX load value, DPALT controls, and PLL update override registers.
- `regRDPCSPIPE0_RDPCSPIPE_PHY_CNTL6` and `regRDPCSPIPE1_RDPCSPIPE_PHY_CNTL6` are defined at lines 578-587. Lines 589-595 add explicit hack aliases for `regRDPCSPIPE2`, `regRDPCSPIPE3`, and `regRDPCSPIPE4`, reusing the pipe0/pipe1 offsets rather than defining distinct address blocks.
- `regDC_*`, `regDCIO_*`, `regUNIPHY*`, and GPIO/AUX/DDC/HPD symbols at lines 597-747 expose DCIO common and chip-level registers.
- `regDCIO_UNIPHY[1-4]_UNIPHY_MACRO_CNTL_RESERVED[0-57]` at lines 749-1226 expose repeated reserved UNIPHY macro-control slots for instances 1 through 4.
- `ixDPCSSYS_CR0_*` begins at line 1229 and continues through the chunk boundary. These are indirect CR register indices for CR0, not MMIO offsets. The chunk covers CR0 supervisor/common registers, lane0/lane1/lane2 complete raw-lane families, and most of rawlane3 up through `ixDPCSSYS_CR0_RAWLANE3_DIG_RX_CTL_RX_DATA_EN_OVRD_CTL` at line 2485.

The companion shift/mask definitions are not in this file. They are expected from the paired `dpcs_4_2_3_sh_mask.h`, which is included alongside this header by `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`.

## Address-Block Layout

Visible address blocks in this chunk:

- `dpcssys_dpcssys_cr0_dispdec` through `dpcssys_dpcssys_cr4_dispdec`: five CR address/data MMIO windows, with base addresses stepping by `0x360`.
- `dpcssys_pwrseq0_dispdec_pwrseq_dispdec` and `dpcssys_pwrseq1_dispdec_pwrseq_dispdec`: two power-sequencer blocks, base `0x0` and `0x1b0`.
- `dpcssys_dpcs0_rdpcstx0_dispdec` through `dpcssys_dpcs0_rdpcstx4_dispdec`: five transmitter blocks, also following the `0x360` instance spacing.
- `dpcssys_dpcs0_rdpcspipe0_dispdec` and `dpcssys_dpcs0_rdpcspipe1_dispdec`: two pipe blocks for `RDPCSPIPE_PHY_CNTL6`, plus three bring-up hack aliases for pipe2/3/4.
- `dpcssys_dcio_dcio_dispdec` and `dpcssys_dcio_dcio_chip_dispdec`: common DCIO and GPIO/AUX/DDC/HPD register surfaces.
- `dpcssys_dcio_dcio_uniphy1_dispdec` through `dpcssys_dcio_dcio_uniphy4_dispdec`: four UNIPHY macro reserved ranges.
- `dpcssys_cr0_rdpcstxcrind`: CR0 indirect register index space beginning at `ixDPCSSYS_CR0_SUP_DIG_IDCODE_LO`.

There is notable address overlap by design. For example, `regDPCSSYS_CR0_DPCSSYS_CR_ADDR` and `regRDPCSTX0_RDPCS_TX_CR_ADDR` both resolve to `0x2934`; the former names the generic CR window while the latter names the same offset through the RDPCSTX0 address block. Similar aliases appear for instances 1-4.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time control is the include guard. The actual control flow is in consumers that choose these macros for MMIO or indirect CR accesses.

The implicit access pattern is:

1. Consumer code includes `dpcs_4_2_3_offset.h` and the paired `dpcs_4_2_3_sh_mask.h`.
2. For direct MMIO registers, code passes `reg...` offsets plus `_BASE_IDX` metadata into AMD display register accessor macros/tables.
3. For CR-indexed registers, code writes an `ixDPCSSYS_CR0_*` value through the CR address/data window, whose direct MMIO registers are defined by the `regDPCSSYS_CR0_*` or `regRDPCSTX0_RDPCS_TX_CR_*` symbols.

The direct include observed for this exact header is `dcn316_resource.c`, where it is included next to `dcn_3_1_6_offset.h`, `dcn_3_1_6_sh_mask.h`, and `dpcs_4_2_3_sh_mask.h`. That consumer also defines `DPCS_BASE__INST0_SEG*` values nearby, so these offsets depend on the driver register access layer combining offset macros with ASIC-specific segment/base metadata.

## State And Data Model

This chunk encodes hardware state addresses rather than software state. The relevant state categories are:

- Panel and backlight state: `PWRSEQ` panel sequencing control/state/delay/ref-divider registers and `BL_PWM` control/period/lock registers.
- Link/transmitter state: `RDPCSTX` control, clock, interrupt, PLL update, SRAM, debug, PHY control, fuse, DPALT, and PLL override registers for five instances.
- DCIO pin/link state: common DCIO clock/ref-clock, UNIPHY link/channel crossbar controls, generic GPIO, DDC GPIO, VGA DDC, GENLK, HPD, PWRSEQ GPIO, AUX controls, RX enable, pullup, and pad-power state registers.
- UNIPHY reserved state: reserved macro-control slots for UNIPHY1-4, which may be accessed by generated register tables even though the names do not describe fields.
- CR0 indirect PHY state: supervisor PLL/clock/rtune controls, lane ASIC override/status, TX power, RX status/adaptation, IRQ controls, PMA/PCS interfaces, TX/RX control, and debug/OCLA registers.

The `ixDPCSSYS_CR0_*` naming pattern carries an internal hierarchy in the macro name: CR instance (`CR0`), lane/rawlane (`LANE0`, `RAWLANE1`, etc.), functional area (`DIG_TX_PWRCTL`, `DIG_RX_STAT`, `DIG_IRQ_CTL`, `DIG_PMA_XF`, `DIG_PCS_XF`, `DIG_TX_CTL`, `DIG_RX_CTL`), and register semantic.

## Dependencies

This header depends only on the C preprocessor and has no included headers in this chunk. Functional use depends on:

- `dpcs_4_2_3_sh_mask.h` for field shift/mask definitions corresponding to these offsets.
- AMD display register access helpers that understand `reg...` symbols, `_BASE_IDX` values, and ASIC base/segment tables.
- DPCS base definitions supplied by the consumer, such as `DPCS_BASE__INST0_SEG*` near the include site in `dcn316_resource.c`.
- Sibling generated DPCS offset headers for other ASIC revisions (`dpcs_4_2_0_offset.h`, `dpcs_4_2_2_offset.h`, `dpcs_3_1_4_offset.h`, etc.), which expose similar names with revision-specific line placement and possible offset differences.

## Risks And Sharp Edges

- Generated macro names are the ABI between register spec generation and driver resource tables. Renaming or deleting a macro can break compile-time register list construction even if no direct `rg` hit exists for the individual symbol.
- `reg...` direct offsets and `ix...` indirect indices are different address spaces. Using an `ixDPCSSYS_CR0_*` value as a direct MMIO offset, or using a `reg...` offset as a CR index, would access the wrong hardware register.
- Address aliasing is intentional but easy to misread. The DPCSSYS CR address/data names and RDPCSTX CR address/data names share numeric offsets for each instance.
- The bring-up hack at lines 589-595 states that the driver should not need RDPCS registers and aliases pipe2/3/4 to pipe0/pipe1 offsets. Any code relying on those aliases may be hardware-revision-sensitive.
- All `_BASE_IDX` values in this chunk are `2`; consumers must still preserve the companion macros because the register accessor layer may depend on base index metadata even when the value looks uniform.
- Reserved UNIPHY macros expose contiguous numeric offsets with little semantic guidance. Misuse requires cross-checking the register spec or the paired mask header, because this offset header alone does not describe fields.

## Unresolved Cross-Chunk References

- The `dpcssys_cr0_rdpcstxcrind` address block is incomplete at this chunk boundary. Line 2485 stops inside the `RAWLANE3_DIG_RX_CTL` group; lines after this chunk continue with more rawlane3 RX/PCS registers and then additional CR index spaces.
- CR instances beyond `CR0` are not visible in this chunk except for their direct CR address/data windows. Later chunks likely define `ixDPCSSYS_CR1_*`, `ixDPCSSYS_CR2_*`, and related indirect spaces.
- The include guard is opened here but closes much later in the file, outside this chunk.
- Field-level meaning is unresolved in this chunk because shifts and masks live in `dpcs_4_2_3_sh_mask.h`, not in the offset header.
- Whole-file integration cannot be finalized from this chunk alone because later chunks may add additional direct blocks, indirect CR blocks, aliases, or revision-specific comments that affect the complete register surface.
