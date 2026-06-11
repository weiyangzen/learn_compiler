## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_11_2_d.h`

This chunk is a generated MMIO register-address header for DCE 11.2 display/PHY blocks. It contains only `#define` macros mapping symbolic register names to numeric offsets, covering the tail of the file from per-lane combo-PHY TX controls through common PHY, combo-PHY PLL, display PLL (`PPLL_*`), and `DPCSTX*` registers, then closes the include guard.

Important symbols and configuration:
- Per-lane TX register families repeat across lanes 0-3 and PHY instances 0-7: `mmCMD_BUS_TX_CONTROL_LANE*`, `mmMARGIN_DEEMPH_LANE*`, `mmCMD_BUS_GLOBAL_FOR_TX_LANE*`, and many `mmTX_DISP_RFU*` reserved fields.
- Common combo-PHY control families repeat across `DC_COMBOPHYCMREGS0..7`: `mmCOMMON_MAR_DEEMPH_NOM`, `mmCOMMON_LANE_PWRMGMT`, `mmCOMMON_TXCNTRL`, `mmCOMMON_LANE_RESETS`, `mmCOMMON_ZCALCODE_CTRL`, plus several `COMMON_DISP_RFU*`.
- Combo-PHY PLL families repeat across `DC_COMBOPHYPLLREGS0..7`: `mmFREQ_CTRL0..3`, `mmBW_CTRL_COARSE/FINE`, `mmCAL_CTRL`, `mmLOOP_CTRL`, `mmDEBUG0`, `mmVREG_CFG`, `mmOBSERVE0/1`, `mmDFT_OUT`, `mmPLL_WRAP_CNTRL*`.
- Display PLL families repeat across `DC_DISPLAYPLLREGS0..2`: `mmPPLL_*` controls for mode, frequency, bandwidth, calibration, loop, refclk, clkout, analog, postdiv, debug, observe, update, and status.
- DisplayPort combo serializer blocks repeat across `DPCSTX0..7`: `mmDPCSTX_*` PHY, TX clock/control, CBUS, error/status, indexed access, and debug registers.
- Naming pattern matters: plain names alias instance 0, while prefixed forms such as `mmDC_COMBOPHYTXREGS3_*` or `mmDPCSTX5_*` give the exact per-instance offset.

Dependencies and integration role:
- This header is preprocessor-only input for AMD DRM driver code that performs register programming; it provides the address side of the hardware ABI.
- It integrates with low-level register read/write paths by supplying stable symbolic names instead of hardcoded offsets.
- No executable logic, structs, enums, or inline helpers are present in this chunk.

Risks:
- Heavy aliasing can hide that one symbolic register has many per-instance forms; using the unqualified alias when a nonzero instance is required would hit the wrong block.
- Lane- and instance-indexed families are visually repetitive, so copy/paste mistakes are easy.
- `RFU` entries are explicitly reserved/opaque; writing them without external hardware documentation is risky.
- Numeric offsets are raw and untyped, so there is no compile-time protection against mixing TX/common/PLL/DPCSTX address spaces.

Study notes:
- Read this as a register map, not logic: value is in the naming taxonomy and offset layout.
- Group symbols by subsystem first: `COMBOPHYTXREGS`, `COMBOPHYCMREGS`, `COMBOPHYPLLREGS`, `DISPLAYPLLREGS`, `DPCSTX`.
- The repeated suffixes reveal hardware shape: 4 TX lanes, 8 combo-PHY/DP instances, 3 display PLL instances in this visible portion.
- If tracing driver code later, these macros will likely appear in sequences that program one lane or one PHY instance at a time; the exact macro variant chosen is the key signal.
