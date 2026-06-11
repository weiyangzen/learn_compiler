# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_0_0_offset.h

Source group: `group-001472-c396065e63eb`
Grouped report: `Docs/researches/groups/group-001472-c396065e63eb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_0_0_offset.h`

Purpose: auto-generated register-offset header for AMD DPCS 4.0.0 display/DCIO hardware. It provides symbolic MMIO register addresses plus `*_BASE_IDX` values for two address blocks: `dpcssys_dcio_dcio_dispdec` and `dpcssys_dcio_dcio_chip_dispdec`.

Important symbols/configuration:
- Core DCIO/control registers: `regDCIO_CLOCK_CNTL`, `regDC_REF_CLK_CNTL`, `regDCIO_SOFT_RESET`, `regINTERCEPT_STATE`, `regDCIO_DEBUG*`, `regDBG_OUT_CNTL`.
- UNIPHY link/xbar registers for PHYs A-E: `regUNIPHY{A..E}_LINK_CNTL`, `regUNIPHY{A..E}_CHANNEL_XBAR_CNTL`.
- DDC/AUX/GPIO register banks: `regDC_GPIO_DDC{1..5}_*`, `regDC_GPIO_DDCVGA_*`, `regPHY_AUX_CNTL`, `regDC_GPIO_AUX_CTRL_{0,1,3,4,5}`, `regAUXI2C_PAD_ALL_PWR_OK`.
- Repeated `*_BASE_IDX 2` suggests these offsets are used with a shared register-base table elsewhere rather than absolute addresses.

Dependencies and integration role:
- This file is a leaf data definition header. It depends only on preprocessor inclusion.
- It is meant to pair with a corresponding shift/mask header so driver code can do register read/modify/write by symbolic name rather than raw literals.
- Likely consumed by DC/display driver code that programs link routing, AUX/DDC pads, backlight/power sequencing, and debug/test paths.

Risks:
- Pure macro tables have no type safety; misuse of the wrong register symbol or block is easy.
- `base address: 0x0` comments mean the offsets are not standalone physical addresses; callers must apply the correct base/index mapping.
- Hardware-generation specificity is high: using these offsets with another ASIC revision would silently target the wrong registers.

Study notes:
- The file reveals the hardware surface area more than behavior: clocking, PHY muxing/inversion, GPIO-based DDC/AUX control, power sequencing, and debug/test instrumentation.
- UNIPHY coverage here is A-E in offsets, while later mask definitions mention additional PHY/AUX indices; that mismatch is worth watching when correlating with other revision headers or driver code.
