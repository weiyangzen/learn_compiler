## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`

This chunk is part of an AMDGPU DCN 3.2.0 ASIC register offset header. It defines preprocessor constants mapping symbolic display-engine register names to numeric register offsets, plus matching `_BASE_IDX` constants. The visible chunk is data-only C header content: no functions, structs, includes, or conditional compilation appear here.

Important visible register groups include:

- OPP/FMT pipeline registers for instances 2 and 3: `regFMT2_*`, `regFMT3_*`, `regOPPBUF2_*`, `regOPPBUF3_*`, `regOPP_PIPE*_OPP_PIPE_CONTROL`, and `regOPP_PIPE_CRC*_*`.
- Display pattern generator and DSC routing: `regDPG3_*`, `regDSCRM0_DSCRM_DSC_FORWARD_CONFIG` through `regDSCRM3_*`.
- Output pixel timing/controller blocks: `regODM0_*` through `regODM3_*`, and extensive `regOTG0_*` through `regOTG3_*`.
- Misc OPTC and hot-plug-detect blocks: `regGSL_SOURCE_SELECT`, `regOPTC_CLOCK_CONTROL`, `regODM_MEM_PWR_*`, `regHPD0_*` through `regHPD4_*`.
- DisplayPort and digital encoder blocks: `regDP0_*` through `regDP4_*`, and `regDIG0_*` through partial `regDIG4_*`.

All visible `_BASE_IDX` values are `2`, so consumers likely combine these symbolic offsets with a base-indexed register access mechanism. The repeated instance patterns are important: OTG instances advance by register-index strides such as `0x1b2a`, `0x1baa`, `0x1c2a`, `0x1caa`; DP instances advance from `0x2108` to `0x2208`, `0x2308`, etc.; DIG instances similarly occupy paired address regions before each DP block.

Dependencies are purely preprocessor-level. This header is intended to be included by AMD display driver code that performs MMIO/register access using these `reg...` symbols. The comments label hardware address blocks and base addresses, which are documentation for the generated register map rather than executable configuration.

Integration risk is high if edited manually: these constants are hardware ABI-like data, and a single wrong offset can send register writes to the wrong display block. The chunk also starts and ends mid-file, with the final visible line truncated at `regDIG4_HDMI_ACR_44_1`, so this partial view should not be treated as a complete register set. Study this as a generated mapping table: look for instance symmetry, gaps in offsets, and matching `_BASE_IDX` definitions when tracing display timing, HPD, DP link training, HDMI packet/audio, CRC, DSC, or ODM/OTG behavior.
