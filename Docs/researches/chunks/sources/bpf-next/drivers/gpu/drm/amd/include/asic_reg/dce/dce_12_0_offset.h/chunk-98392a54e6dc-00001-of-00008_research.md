## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_12_0_offset.h`

Purpose: this header is an ASIC-specific register offset table for AMD DCE 12.0 display hardware. It exposes preprocessor constants for MMIO register addresses, grouped by `addressBlock` comments, plus a companion `*_BASE_IDX` value that appears to select the register aperture/base among multiple hardware index spaces.

Important symbols/configuration:
- Every register is defined as `#define mm... <offset>` with a paired `#define mm..._BASE_IDX <n>`.
- Visible groups include:
  - Legacy VGA and display core control: `mmVGA_*`, `mmD1VGA_CONTROL`..`mmD6VGA_CONTROL`, `mmDCE_VERSION`, `mmDISP_INTERRUPT_STATUS*`.
  - Perf counters/monitors: `mmDC_PERFMON0_*`, `mmDC_PERFMON1_*`, `mmDC_PERFMON9_*`, `mmDC_PERFMON13_*`, `mmDCCG_PERFMON_*`.
  - Clocking/PLL: `mmPPLL_*`, `mmPHYPLL*`, `mmPIXCLK*`, `mmDP_DTO*`, `mmDENTIST_DISPCLK_CNTL`, `mmREFCLK_*`, `mmSYMCLK*`.
  - Memory/compression/power: `mmFBC_*`, `mmPIPE*_PG_*`, `mmDCI_MEM_PWR_*`, `mmDCO_MEM_PWR_*`, `mmDCCG_GATE_DISABLE_CNTL*`.
  - Writeback/capture/scaler: `mmMCIF_WB0_*`..`mmMCIF_WB2_*`, `mmCWB0_*`, `mmCWB1_*`, `mmWB_*`, `mmCNV_*`, `mmWBSCL_*`.
  - Display microcontroller and backlight: `mmDMCU_*`, `mmMASTER_COMM_*`, `mmSLAVE_COMM_*`, `mmBL1_PWM_*`, `mmDC_ABM1_*`.
  - Audio/display I/O: `mmAZALIA_*`, `mmDAC_*`, `mmDC_I2C_*`, `mmGENERIC_I2C_*`, `mmDC_GPIO_*`, `mmUNIPHY*`, `mmDCIO_*`.
  - DP receiver/PHY: `mmDPRX_AUX_*`, `mmDPRX_DPHY_*`, `mmDCRX_*`.
- The file uses dense aliasing: multiple symbolic names can share the same numeric offset, sometimes intentionally for indexed/data-port semantics (`mmCRTC8_IDX` and `mmCRTC8_DATA`) or different block apertures.

Dependencies:
- This header has no code-level dependencies beyond the preprocessor, but it is only useful together with register access helpers and companion bitfield/mask headers that interpret individual register fields.
- Consumers are likely low-level AMD display driver code that performs `readl/writel`-style access using these constants and the matching `BASE_IDX`.

Integration role:
- It is a hardware ABI description layer: driver code includes this header to bind symbolic register names to exact offsets for the DCE 12.0 generation.
- The `addressBlock` comments document the logical hardware sub-block behind each range, which helps map driver subsystems to register regions.
- Because values are compile-time macros, this file is part of the binary-tooling surface for any code generated or specialized per ASIC family.

Risks:
- No type safety or namespace isolation beyond macro naming; accidental misuse of an offset with the wrong base index is easy.
- Heavy aliasing means numeric equality does not imply semantic interchangeability.
- “Reserved” macro runs such as `mmPLL_MACRO_CNTL_RESERVED*`, `mmDPHY_MACRO_CNTL_RESERVED*`, and `mmDCRX_PHY_MACRO_CNTL_RESERVED*` suggest opaque/generated regions where intent is undocumented in this file.
- This chunk is truncated mid-definition (`mmDCRX_PHY_MACRO_CNTL_RESERVED16`), so it is not a complete view of the header.

Study notes:
- Read this file as a register map, not logic. The useful structure is the block grouping and naming prefixes.
- `BASE_IDX` appears as important as the offset; study both together.
- Prioritize prefixes matching the subsystem under investigation: `DMCU`, `AZALIA`, `MCIF_WB`, `DPRX_DPHY`, `DC_GPIO`, `PPLL`, `FBC`, `DMIF`.
- When tracing driver behavior, first identify the block prefix, then the address block section, then look for a separate mask/shift header for field meanings.
