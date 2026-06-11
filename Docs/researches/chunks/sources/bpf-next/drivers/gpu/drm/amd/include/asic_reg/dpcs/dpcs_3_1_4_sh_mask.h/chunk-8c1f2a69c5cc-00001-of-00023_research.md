## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`

**Purpose:**  
Partial AMDGPU ASIC register bitfield header for DPCS 3.1.4. It defines C preprocessor constants for register field shifts and masks under `DPCSSYS_CR0_*`, mostly 16-bit `L` masks used to pack, extract, or update hardware register fields.

**Important symbols/configuration:**  
- Include guard: `_dpcs_3_1_4_SH_MASK_HEADER`.
- Address block comment: `dpcssys_cr0_rdpcstxcrind`.
- Register families visible in this chunk:
  - `SUP_DIG_*`: reference clock overrides, MPLLA/MPLLB clocking, PLL overrides, SSC, charge pump, bandgap, RTUNE, analog override/status.
  - `LANE0_*` and `LANE1_*`: per-lane TX/RX override, ASIC input/output, power control, DCC DAC, clock alignment, LBERT, RX statistics.
  - Repeated A/B PLL blocks: `MPLLA_*` and `MPLLB_*`.
  - Repeated lane blocks: `LANE0_*` and `LANE1_*`, with mostly parallel field layouts.
- Naming convention is consistent:  
  `REGISTER__FIELD__SHIFT` gives bit offset, and `REGISTER__FIELD_MASK` gives the shifted mask.

**Dependencies:**  
This chunk has no includes and no executable code. It depends only on the C preprocessor. The comments and naming imply it is paired with address/offset register definitions elsewhere, but those files are not visible in this prompt.

**Integration role:**  
This header is hardware-description data for AMD display/PHY driver code. Consumers can use these constants with register read-modify-write helpers to isolate fields such as PLL enable, HDMI mode, TX/RX power states, calibration, equalization, lane loopback, and status bits.

**Risks:**  
- These constants encode hardware ABI. A wrong shift or mask can program reserved bits or misconfigure clocks, PLLs, lanes, RX/TX power, or calibration.
- Many fields are duplicated across `MPLLA`/`MPLLB` and `LANE0`/`LANE1`; copy-paste drift is a realistic maintenance risk.
- Reserved fields are explicitly maskable in many registers, so writers must preserve or clear them according to hardware requirements not shown here.
- The chunk is truncated at `DPCSSYS_CR0_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P0__`, so lane1 RX power-state definitions are incomplete in this view.
- Some visible names contain quirks, e.g. `SHIFT_MASTER_LANE_ORVD_EN`; consumers must use exact macro names.

**Study notes:**  
Read this as a generated register map, not hand-written logic. The main things to verify when using it are field width, bit position, reserved-bit handling, and whether the selected lane/PLL variant matches the hardware path being programmed. For binary/tooling analysis, these masks are useful anchors for identifying MMIO bit manipulation patterns in compiled driver code.
