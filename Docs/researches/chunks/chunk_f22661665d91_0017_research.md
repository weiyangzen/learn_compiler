# Chunk Research: chunk_f22661665d91_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`  
Line range: 39260-41619

## Scope

This chunk is a generated-style AMD NBIO 6.1 register bitfield header segment. It exports only C preprocessor constants: every visible API is a `#define` for a register field shift or mask, using the local convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask.
- Register comment markers such as `//PCIE_PRBS_MISC` and `//DWC_E12MP_PHY_X4_NS_X4_0_SUP_DIG_REFCLK_OVRD_IN` group the following field constants.

There are no functions, structs, enums, inline helpers, runtime statements, includes, or local storage in this range.

## API Surface

The chunk begins with the tail of `PCIE_PERF_COUNT1_SLV_NS_C_CLK`, exposing `COUNTER1` shift and full 32-bit mask. It then defines PCIe performance counter selection and counter registers:

- `PCIE_PERF_CNTL_EVENT0_PORT_SEL` and `PCIE_PERF_CNTL_EVENT1_PORT_SEL` select event ports for TXCLK, MST_R_CLK, MST_C_CLK, SLV_R_CLK, SLV_S_C_CLK, SLV_NS_C_CLK, and TXCLK2 nibbles.
- `PCIE_PERF_CNTL_TXCLK2` carries `EVENT0_SEL`, `EVENT1_SEL`, and upper-byte counter fields.
- `PCIE_PERF_COUNT0_TXCLK2` and `PCIE_PERF_COUNT1_TXCLK2` expose full-width 32-bit counter fields.

The PCIe PRBS block exports masks and shifts for pseudo-random bit sequence diagnostics:

- `PCIE_PRBS_CLR`, `PCIE_PRBS_STATUS1`, `PCIE_PRBS_STATUS2`, and `PCIE_PRBS_FREERUN` cover clear, polarity, error status, lock status, bit-count done, and freerun lane bitfields.
- `PCIE_PRBS_MISC` covers PRBS enable, test mode, user-pattern toggle, 8-bit selection, comma count, lock count, data rate, and error-check mask.
- `PCIE_PRBS_USER_PATTERN`, `PCIE_PRBS_LO_BITCNT`, `PCIE_PRBS_HI_BITCNT`, and `PCIE_PRBS_ERRCNT_0` through `_15` expose pattern, bit count, and per-lane error counters.

The software reset block defines command, status, control, and write-enable fields:

- `SWRST_COMMAND_STATUS` covers reconfigure/atomic reset control bits, completion/wait state, upstream/downstream software link resets, config-only and PHY-calibration reset modes, and link reset type encodings.
- `SWRST_GENERAL_CONTROL` enables reconfigure and atomic reset behavior, reset timing, link-up wait behavior, register-idle blocking, config transfer mode, PCS hold bypass, MP1 crossfire lockdown, and SDP reset ignore.
- `SWRST_COMMAND_0` and `SWRST_COMMAND_1` expose reset command bits for port config resets, BIF0 global/calib/core/register/PHY/sticky/config resets, PCS reset bits 0-15, AXI/config/LNC/monitor/HLTR/CPM/PHY resets, clock switching, and strap toggling.
- `SWRST_CONTROL_0` through `_5` provide parallel reset-control enable families: `RCEN`, `ATEN`, and write-enable forms for the same port, BIF0, PCS, AXI, config, LNC, monitor, HLTR, CPM, PHY, and strap-valid fields.
- `SWRST_CONTROL_6` exposes training-hold bits `HOLD_TRAINING_A` through `HOLD_TRAINING_K`.
- `SWRST_EP_COMMAND_0` and `SWRST_EP_CONTROL_0` expose endpoint config-only, hot-reset, link-down-reset, and link-disable-reset command/enable fields.

Additional NBIO/SMU-related register masks in this chunk include:

- `CPM_CONTROL` for LCLK/TXCLK/refclk clock gating, latency controls, receiver-detect clock, CLKREQb ungate, and spare fields.
- `SMN_APERTURE_ID_A` and `_B` for SMU, PCS, IOHUB, and NBIF aperture IDs.
- `RSMU_MASTER_CONTROL`, `RSMU_SLAVE_CONTROL`, `RSMU_POWER_GATING_CONTROL`, `RSMU_BIOS_TIMER_CMD`, and `RSMU_BIOS_TIMER_CNTL`.
- `LNCNT_CONTROL`, `CFG_LNC_WINDOW_REGISTER`, `LNCNT_QUAN_THRD`, `LNCNT_WEIGHT`, `LNC_TOTAL_WACC_REGISTER`, `LNC_BW_WACC_REGISTER`, and `LNC_CMN_WACC_REGISTER`.
- `SMU_INT_PIN_SHARING_PORT_INDICATOR` and `SMU_PCIE_FENCED1_REG`.
- `SMU_PCIE_FENCED2_REG` appears only as a comment marker with no field macros visible before the next address block marker.

At line 39952 the chunk enters the address block `nbio_pipe_pcs_dwc_e12mp_phy_x4_ns0_dwc_e12mp_phy_x4_ns_UP16_dwc_e12mp_phy_x4_ns_UP16_mem_map`. The visible DWC E12MP PHY x4 namespace exports masks for supervisor digital, supervisor analog, RTUNE, lane0 ASIC, TX power, RX power, RX VCO calibration, RX alignment, LBERT, CDR/DPLL, and early RX adaptation-control registers. Major groups include:

- Identification and reference clock override: `SUP_DIG_IDCODE_LO`, `SUP_DIG_IDCODE_HI`, `SUP_DIG_REFCLK_OVRD_IN`.
- MPLLA/MPLLB override and ASIC-input programming: `MPLLA_B_DIV_CLK_OVRD_IN`, `MPLLA_OVRD_IN_0..2`, `MPLLB_OVRD_IN_0..2`, `MPLLA_ASIC_IN_0..2`, `MPLLB_ASIC_IN_0..2`, and `MPLLA_B_DIV_CLK_ASIC_IN`.
- Supervisor override/status and level control: `SUP_OVRD_IN`, `SUP_OVRD_OUT`, `LVL_OVRD_IN`, `ASIC_IN`, `LVL_ASIC_IN`.
- Analog override/status for PLLs and tuning: `ANA_MPLLA_OVRD_OUT`, `ANA_MPLLB_OVRD_OUT`, `ANA_RTUNE_OVRD_OUT`, `ANA_RX_TERM_OVRD_OUT`, `ANA_STAT`, and `SUP_ANA_*` MPLLA/MPLLB/RTUNE/switch/bandgap registers.
- MPLL power control, calibration, status, timing thresholds, coarse tuning, skip-calibration, and SSC frequency/phase registers for both MPLLA and MPLLB.
- RTUNE configuration, status, set values, and observed values for RX, TXDN, and TXUP.
- Lane0 ASIC override/input/output groups for lane, TX, RX, RX EQ, RX CDR/VCO, and associated outputs.
- Lane0 TX and RX power-state and power-up timing fields, lane BERT controls, RX VCO calibration controls/status, RX alignment/XAUI comma mask, RX LBERT control/error count, CDR controls/status, DPLL frequency/bounds, and RX adaptation-control config registers `ADPT_CFG_0` through the beginning of `ADPT_CFG_8`.

## Control Flow

There is no executable control flow in this chunk. Control is represented declaratively by register field names and bit assignments. Runtime users elsewhere will combine these constants with register read/modify/write helpers, typically by shifting field values by `__SHIFT` and constraining or extracting them with `_MASK`.

The only ordering signal inside this chunk is source ordering: related `_SHIFT` definitions precede their corresponding `_MASK` definitions under each register comment. The transition from NBIO/PCIe-facing registers to DWC PHY registers is marked by the address-block comment at line 39952.

## State

This header chunk does not allocate or mutate software state. It describes hardware state layouts:

- 32-bit NBIO/PCIe registers dominate the performance, PRBS, reset, CPM, SMN, RSMU, LNCNT, and SMU groups.
- The DWC E12MP PHY address block mostly exposes 16-bit register layouts, visible through `0xFFFFL`, `0xFC00L`, `0xE000L`, and similar 16-bit masks.
- Several fields represent hardware status rather than writable control, including PRBS lock/error state, reset completion/wait state, MPLL power/calibration state, RTUNE status, RX VCO status, CDR status, and LBERT error count.
- Many fields are explicitly reserved, especially in the DWC PHY section. These constants document reserved bit positions but do not imply that software should write nonzero values there.

## Dependencies

This chunk has no textual include dependencies of its own, but it depends on the larger generated header contract:

- Consumers need matching register address definitions from adjacent AMD NBIO 6.1 headers, commonly the paired offset/header files for this ASIC register block.
- The symbols are intended for AMDGPU/DRM low-level register access code that already knows the target MMIO/SMN address, register width, and access sequencing.
- The DWC E12MP PHY fields are tied to the address block named in the comment. Correct use depends on the corresponding address map and lane/instance selection, which are outside this chunk.
- Macro names must remain synchronized with any generated register accessor code or scripts that construct names from register and field identifiers.

## Risks

- The line range starts in the middle of `PCIE_PERF_COUNT1_SLV_NS_C_CLK`; the register comment and any preceding related fields are outside this chunk.
- The line range ends in the middle of `DWC_E12MP_PHY_X4_NS_X4_0_LANE0_DIG_RX_ADPTCTL_ADPT_CFG_8`; only the `__SHIFT` fields are visible here, while corresponding masks likely continue in the next chunk.
- Because these are raw register bit definitions, a wrong shift or mask can silently corrupt unrelated hardware bits during read/modify/write operations.
- Reserved-field masks are exported like normal fields. Call sites must avoid treating reserved bits as usable controls unless the hardware programming guide says otherwise.
- Several reset and clock/power-control fields can affect PCIe link training, PHY state, fabric resets, or SMU/BIOS interactions. Misuse can produce link loss, hangs, or platform-dependent behavior.
- The generated naming convention includes very long macro names. Manual edits or ad hoc string generation in consumers are prone to typo-driven build failures.

## Unresolved Cross-Chunk References

- Previous chunk context is needed for the full `PCIE_PERF_COUNT1_SLV_NS_C_CLK` register block and for the register/address definitions preceding line 39260.
- Previous chunks likely contain earlier PCIe performance counter groups for TXCLK, MST, and slave clocks that pair with the event-port selectors visible here.
- The empty `SMU_PCIE_FENCED2_REG` marker may be intentional if the register has no generated fields, but confirmation requires adjacent source or generator context.
- Next chunk context is needed for the rest of `DWC_E12MP_PHY_X4_NS_X4_0_LANE0_DIG_RX_ADPTCTL_ADPT_CFG_8`, including masks for the visible `DFE1_MU`, `DFE2_MU`, `DFE3_MU`, `DFE4_MU`, `DFE5_MU`, and reserved fields.
- Later chunks likely continue lane0 RX adaptation controls and may define equivalent lane1-lane3 or additional PHY instance macros that consumers use alongside this lane0 subset.
