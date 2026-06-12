# Chunk Research: chunk_d74dd4bd79ae_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/pcie/pcie_6_1_0_sh_mask.h`
Line range: 2357-4250

## Scope

This chunk is the second and final slice of the generated-style PCIe 6.1.0 shift/mask header. It contains C preprocessor constants only: register-field `__SHIFT` values and matching `_MASK` values. There are no functions, structs, enums, variables, branches, loops, or inline helpers in the range.

The chunk starts mid-register in `PCIE_CNTL`, at `PCIE_CNTL__RX_RCB_UNEXP_CPL_DIS__SHIFT`. The earlier `PCIE_CNTL` shifts for fields such as `HWINIT_WR_LOCK`, `LC_HOT_PLUG_DELAY_SEL`, `UR_ERR_REPORT_DIS`, `PCIE_MALFORM_ATOMIC_OPS`, `PCIE_HT_NP_MEM_WRITE`, `RX_SB_ADJ_PAYLOAD_SIZE`, `RX_RCB_ATS_UC_DIS`, `RX_RCB_REORDER_EN`, and `RX_RCB_INVALID_SIZE_DIS` are in the previous chunk, while their masks are visible here. The range continues through the remaining PCIe control, status, PM, PHY, SDP, perf counter, strap, PRBS, software reset, CPM, RX margining, tracking, HIP aperture, lane error counter, and SMU fenced-register fields, then closes the header with `#endif`.

The requested range contains 1,733 `#define` lines: 862 shift definitions and 871 mask definitions. The nine extra masks are explained by the chunk starting after several `PCIE_CNTL` shift definitions but before the corresponding mask definitions.

## APIs And Register Surface

The exported API is the macro namespace consumed by AMDGPU register helpers:

- `PCIE_CNTL`, `PCIE_CONFIG_CNTL`, `PCIE_DEBUG_CNTL`, `PCIE_CNTL2`, `PCIE_RX_CNTL2`, `PCIE_RX_CNTL4`, and `PCIE_RX_CNTL5` fields define controller policy bits for completion handling, unsupported-request behavior, ATS and PASID-related receive behavior, RCB reorder/timeout paths, atomic-op behavior, latency counters, MCA controls, FLR extension mode, and debug selection.
- `PCIE_COMMON_AER_MASK`, `PCIE_BUS_CNTL`, and `PCIE_CFG_CNTL` fields expose error reporting, PME/PMI behavior, and decode access to hidden or generation-specific config registers.
- `PCIE_CI_CNTL`, `PCIE_SDP_CTRL`, `PCIE_SDP_SWUS_SLV_ATTR_CTRL`, `PCIE_SDP_CTRL2`, `PCIE_MST_CTRL_1`, and `PCIE_BW_BY_UNITID` fields describe CI/SDP slave and master behavior: credit allocation, ordering, poisoned-data policy, SDP connection mode, completion timeout mapping, DPC/UR/CA conversions, arbitration weighting, IDO/RO/SNR attribute override controls, master credit advertisement, and performance unit-id selection.
- `PCIE_LC_STATE6` through `PCIE_LC_STATE11`, `PCIE_LC_STATUS1`, `PCIE_LC_STATUS2`, `PCIE_LC_PM_CNTL`, `PCIE_LC_PM_CNTL2`, `PCIE_LC_STRAP_BUFF_CNTL`, `PCIE_LC_DEBUG_CNTL`, and `PCIE_LC_DESKEW_CNTL` fields cover link-controller history/status, CLKREQB port mappings, strap-buffer update behavior, link-controller debug selection, and deskew-related controls.
- `PCIE_P_CNTL`, `PCIE_P_BUF_STATUS`, `PCIE_P_DECODER_STATUS`, `PCIE_P_MISC_STATUS`, `PCIE_P_RCV_L0S_FTS_DET`, and `PCIE_RX_AD` fields describe physical/link-pipe controls and status: powerdown, symbol alignment, ignore-error knobs, electrical-idle handling, block lock, SKP/desckew behavior, buffer occupancy, decoder state, receive-adaptation values, and lane mapping.
- `PCIE_PERF_COUNT_CNTL`, `PCIE_PERF_CNTL_TXCLK1` through `PCIE_PERF_CNTL_TXCLK10`, `PCIE_PERF_COUNT0_TXCLK*`, `PCIE_PERF_COUNT1_TXCLK*`, `PCIE_PERF_CNTL_EVENT_LC_PORT_SEL`, and `PCIE_PERF_CNTL_EVENT_CI_PORT_SEL` define repeated performance-monitor selectors, full flags, counter words, and LC/CI port event routing.
- `PCIE_STRAP_F0`, `PCIE_STRAP_MISC`, `PCIE_STRAP_MISC2`, `PCIE_STRAP_PI`, and `PCIE_STRAP_I2C_BD` fields expose strap-derived configuration for endpoint/root-port capability, link speed/width, lane reversal, ATS/PRI/PASID/atomic capabilities, ASPM/LTR/OBFF support, BAR memory-size behavior, I2C board identification, and related PCIe feature advertising.
- `PCIE_PRBS_*` fields cover PRBS clear/status, free-run mode, clock/control selection, user pattern, bit counters, and per-lane error counters 0-15.
- `SWRST_COMMAND_STATUS`, `SWRST_GENERAL_CONTROL`, `SWRST_COMMAND_0`, `SWRST_COMMAND_1`, `SWRST_CONTROL_0` through `SWRST_CONTROL_6`, `SWRST_EP_COMMAND_0`, and `SWRST_EP_CONTROL_0` define software-reset command, status, ownership, delay, idle-wait, per-port/per-block resets, and endpoint reset controls.
- `CPM_CONTROL`, `CPM_SPLIT_CONTROL`, `CPM_CONTROL_EXT`, `LC_CPM_CONTROL_0`, and `LC_CPM_CONTROL_1` fields expose clock/power-management and CPM split controls, function power-state behavior, timers, wake controls, link-speed and link-width exit thresholds, and L1/L23 related policy bits.
- `CLKREQB_PAD_CNTL`, `SMN_APERTURE_ID_A`, `SMN_APERTURE_ID_B`, `LNCNT_CONTROL`, `SMU_INT_PIN_SHARING_PORT_INDICATOR`, and `SMU_INT_PIN_SHARING_PORT_INDICATOR_TWO` fields describe pad controls, SMN aperture IDs, lane-count control, and SMU interrupt-pin sharing indicators.
- `PCIE_RXMARGIN_CONTROL_CAPABILITIES`, `PCIE_RXMARGIN_1_SETTINGS`, and `PCIE_RXMARGIN_2_SETTINGS` expose receiver-margining capability and limits: voltage/timing support, sampler/reporting capability, number of steps, max offsets, sampling rates, sample count, max lanes, and error-count limit.
- `PCIE_TX_LAST_TLP*`, `PCIE_RX_LAST_TLP*`, `PCIE_TX_TRACKING_*`, `PCIE_TX_CTRL_4`, `PCIE_TX_STATUS`, `PCIE_TX_F0_ATTR_CNTL`, and `PCIE_TX_SWUS_ATTR_CNTL` fields expose packet capture/tracking, transmit flow-control stall behavior, transmit counters/status, and per-function/SWUS transmit attribute overrides.
- `PCIE_HIP_REG0` through `PCIE_HIP_REG8` describe two HIP aperture base/limit windows, enable bits, PASID mode, request-AT/request-IO modes, and aperture mask bits.
- `PCIE_LANE_ERROR_COUNTERS_0` through `PCIE_LANE_ERROR_COUNTERS_3` provide packed 8-bit error counters for lanes 0-15.
- `SMU_PCIE_FENCED1_REG` and `SMU_PCIE_FENCED2_REG` provide SMU-controlled fenced policy bits for CrossFire lockdown and overclocking enable.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is affected only through compile-time macro substitution:

1. A PCIe/NBIO source includes `pcie_6_1_0_offset.h` and this `pcie_6_1_0_sh_mask.h`.
2. Driver code reads or constructs a 32-bit register value via SOC15/MMIO helpers.
3. Shared helpers such as `REG_SET_FIELD()` and `REG_GET_FIELD()`, or direct bitwise operations, use `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK` to encode or decode field values.
4. The resulting value is written to hardware or interpreted as status/debug/performance data.

The direct in-tree consumer found for this generated header is `sources/linux/drivers/gpu/drm/amd/amdgpu/nbif_v6_3_1.c`, which includes both the PCIe 6.1.0 offset and shift/mask headers. That file uses the PCIe register macros for link-control programming and related NBIF/PCIe behavior, while many fields in this chunk are available as generated API even when not referenced directly in that one source file.

## State And Data Effects

- This chunk defines no mutable C state and performs no hardware access by itself.
- The constants describe the layout of live hardware state inside PCIe registers. Consumers can change link power-management state, error reporting, reset sequencing, performance counter selection, strap-derived feature exposure, PHY/link-pipe behavior, receiver margining, transmit tracking, HIP aperture windows, and SMU-controlled PCIe policy.
- Full-register fields use masks such as `0xFFFFFFFFL`; packed counters and status fields use narrower masks. Multi-field registers require shift/mask coherence so updates do not bleed into adjacent bits.
- Repeated families encode parallel hardware slots: TXCLK performance counter blocks 1-10, PRBS error counters for lanes 0-15, software reset controls for multiple ports/blocks, HIP aperture windows 0-1, and lane error counter packs for lanes 0-15.
- Several fields are likely side-effect or sequencing-sensitive when used by consumers, especially reset command bits, interrupt/status bits, PRBS clear controls, clock/power-management overrides, receiver margining controls, and configuration/strap visibility controls. The header exposes bit locations but not access rules.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/pcie/pcie_6_1_0_offset.h` supplies the corresponding register address macros. This chunk only supplies bitfield positions and masks.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbif_v6_3_1.c` includes this header and the offset header for NBIF v6.3.1 PCIe programming.
- AMDGPU register helpers such as `REG_SET_FIELD()`, `REG_GET_FIELD()`, `RREG32_SOC15()`, `WREG32_SOC15()`, and field-write wrappers depend on the generated macro naming convention `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.
- Hardware semantics depend on AMD PCIe 6.1.0 register metadata or specifications not present in this header. The file provides bit locations, not reset values, enumerated values, access permissions, write-one-to-clear rules, clock-domain restrictions, or required ordering.
- Closely related generated headers under `include/asic_reg/bif`, `include/asic_reg/nbio`, and other PCIe versions share many register-family names, but their layouts are not interchangeable unless the ASIC-specific headers say so.

## Risks And Invariants

- This is hardware ABI data. A one-bit error in a shift or mask can silently misprogram PCIe link control, reset sequencing, error reporting, power management, receiver margining, aperture setup, or performance collection.
- The chunk starts mid-register. Local pair validation reports nine `PCIE_CNTL` mask-only fields because their shift definitions are in the previous chunk. This is a chunk boundary artifact, not evidence of missing definitions in the whole file.
- Token-pasting consumers require exact macro names. Renaming fields, changing double-underscore placement, or normalizing generated names can break builds even if the numeric value is unchanged.
- Some generated names intentionally look redundant, such as `PCIE_HIP_REG8__CI_HIP_MASK_MASK`, because the hardware field name itself includes `MASK`. Automated cleanup must preserve these names.
- Reset, CPM, PRBS, and margining controls can have ordering and side-effect requirements not represented by masks/shifts. Using these fields outside established NBIF/PCIe flows risks unstable links or incomplete reset recovery.
- Strap fields describe capability advertisement and hardware configuration policy. Treating strap-derived fields like ordinary writable runtime knobs may be incorrect unless downstream code and hardware docs confirm writeability.
- Repeated performance-counter and lane-counter blocks should remain independent definitions. A deduplication pass must not collapse them merely because their bit layouts are identical.
- The file closes in this chunk, so accidental edits near the end can affect the include guard and break all users of the generated header.

## Unresolved Cross-Chunk References

- Lines before 2357 are needed to complete the opening part of `PCIE_CNTL`, including the shift definitions for nine fields whose masks are visible in this chunk.
- Earlier chunks contain the file license, include guard opening, address-block comments, PCI command/status/capability fields, earlier link-control fields, and other PCIe register definitions that establish the full macro namespace.
- The matching offset file is required to map each register field to an MMIO register address; this chunk alone cannot locate any field in hardware address space.
- Runtime call paths for most generated fields are outside this chunk. Important users may live in NBIF, PCIe link-control, reset, power-management, debug, SMU, and performance-counter code paths that include these generated headers.
- Field enumerations, legal values, reset defaults, access permissions, privilege restrictions, and required write ordering are not visible and must be resolved from hardware documentation, generated metadata, or established driver users.
