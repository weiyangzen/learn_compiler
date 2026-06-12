# Chunk Research: chunk_9c242d1ee5df_0022

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`  
Line range: 51648-54043

## Scope

This chunk is a generated-style AMD NBIO 7.11 register field header segment. It contains only C preprocessor constants: 2,165 `#define` entries, all in `REGISTER__FIELD__SHIFT` or `REGISTER__FIELD_MASK` form. There are no functions, structs, enums, storage definitions, or executable statements.

The visible source line range begins in the middle of `DEV2_PF3_FLR_RST_CTRL` and ends in the middle of `RCC_EP_DEV0_1_EP_PCIE_INT_STATUS`. The chunk also introduces complete address-block sections for `nbio_nbif0_bif_misc_bif_misc_regblk`, `nbio_nbif0_nbif_sion_SIONDEC`, `nbio_nbif0_bif_ras_bif_ras_regblk`, `nbio_nbif0_rcc_dwn_dev0_BIFDEC1`, and `nbio_nbif0_rcc_dwnp_dev0_BIFDEC1`, plus the beginning of `nbio_nbif0_rcc_ep_dev0_BIFDEC1`.

## APIs And Register Families

- Device/function reset and power-state fields:
  - `DEV2_PF3_FLR_RST_CTRL` is partial at the chunk start; only later shift fields and all masks for PF3 FLR reset are visible.
  - `DEV2_PF4_FLR_RST_CTRL` through `DEV2_PF6_FLR_RST_CTRL` define function-level reset controls for device 2 PF4-PF6: PF config enable, FLR exception enable, sticky enable, privilege enable/sticky, grace mode, grace timeout, and DMA/HST dummy response status fields.
  - `BIF_DEV2_PF0_DSTATE_VALUE` through `BIF_DEV2_PF6_DSTATE_VALUE` expose target D-state, D3-to-D0 reset-needed, and acknowledge D-state fields for device 2 PF0-PF6.
  - `DEV2_PF0_D3HOTD0_RST_CTRL` through `DEV2_PF6_D3HOTD0_RST_CTRL` define D3hot-to-D0 reset policy bits, mirroring the PF config/FLR exception/sticky/privilege pattern without FLR grace fields.
  - `BIF_PORT0_DSTATE_VALUE` through `BIF_PORT2_DSTATE_VALUE` expose port target and acknowledge D-state fields.
- BIF miscellaneous and interrupt line configuration:
  - `MISC_SCRATCH` is a full 32-bit scratch field.
  - `INTR_LINE_POLARITY` and `INTR_LINE_ENABLE` pack per-device interrupt polarity/enable bytes for devices 0-2.
  - `OUTSTANDING_VC_ALLOC` packs DMA outstanding virtual-channel allocation fields for VC0-VC7, DMA outstanding threshold, host VC0/VC1 allocation, and host threshold.
  - `BIFC_MISC_CTRL0`, `BIFC_MISC_CTRL1`, and `BIFC_MISC_CTRL2` define broad NBIF behavior toggles and status/control fields, including virtual-wire unit-id checks, DMA chain/atomic behavior, host arbiter locks, PCIe capability protection, PME turnoff mode, poison/error-reporting options, GMI/SDP data forcing, request attribute masks, and selected data-error override behavior.
- BME, DMA attribute, PASID, and endpoint-function policy:
  - `BIFC_RCCBIH_BME_ERR_LOG0` and `BIFC_RCCBIH_BME_ERR_LOG1` expose BME-low status and clear bits for device/function combinations: dev0 F0-F7 and dev1 F0-F1 in log0, dev2 F0-F6 in log1.
  - `BIFC_DMA_ATTR_OVERRIDE_DEV{0,1,2}_F{0_F1,2_F3,4_F5,6_F7}` repeat a two-function packed layout for IDO posted/non-posted override, block level for IDO, relaxed ordering override, SNR override, and non-IDO block level.
  - `BIFC_DMA_ATTR_CNTL2_DEV0` through `BIFC_DMA_ATTR_CNTL2_DEV2` provide per-function `BLKLVL_BYPASS_PCIE_IDO_CONTROL` bits at four-bit spacing.
  - `BME_DUMMY_CNTL_0` covers BME dummy response statuses for dev0 F0-F7 and dev1 F0-F7; `BME_DUMMY_CNTL_1` covers dev2 F0-F7.
  - `BIFC_PASID_CHECK_DIS` defines per-function PASID check-disable bits for dev0 F0-F7, dev1 F0-F1, and dev2 F0-F6. `BIFC_PASID_STS`, `BIF_PASID_ERR_CLR`, and adjacent `BIF_PASID_ERR_LOG`/`BIF_DMA_MP4_ERR_LOG` comments indicate PASID status/error handling, though the latter two have no fields in this chunk.
- Link, GSI, SDP, ATHUB, and arbitration controls:
  - `BIFC_LC_TIMER_CTRL` defines ASPM idle and L1-exit timer scale halves.
  - `BIFC_THT_CNTL`, `BIFC_HSTARB_CNTL`, and `BIFC_GSI_CNTL` expose credit allocation, ECRC/UR override, NTB ADSC push disable, slave arbitration mode, request/response arbitration modes, completion interleaving, unsupported-request causes, SMN parity/burst/split settings, and HDP uplimit counters.
  - `BIFC_SDP_CNTL_0`, `BIFC_SDP_CNTL_1`, and `BIFC_SDP_CNTL_2` define SDP disconnect hysteresis, disconnect disables, wake/urgent behavior, non-L0 restrictions, atomic stall behavior, and high hysteresis nibbles.
  - `BIFC_ATHUB_ACT_CNTL` defines ATHUB response status type, data-error response status type, request/drop/flush policy bits, and SST post-processing request drop enable.
  - `BIFC_HRP_SDP_*_POOLCRED_ALLOC`, `BIFC_GMI_SDP_*_POOLCRED_ALLOC`, and `BIFC_GMI_SST_*_POOLCRED_ALLOC` define VC0-VC7 pool-credit allocation fields for HRP, GMI SDP, and GMI SST request/data/read-response/write-response paths.
- Performance, power gating, clock gating, and low-power state controls:
  - `BIFC_PERF_CNTL_0` and `BIFC_PERF_CNTL_1` define MMIO and DMA performance counter enables, resets, and select fields. `BIFC_PERF_CNT_*_L32BIT` and `BIFC_PERF_CNT_*_H16BIT` expose low and high counter value pieces.
  - `NBIF_PERF_COM_COUNT_ENABLE`, `NBIF_BX_PERF_CNT_FSM`, and `NBIF_COM_COUNT_VALUE` expose common counter enable/start mode, realtime output selection, reset-delay FSM, done status, and a full 32-bit count value.
  - `NBIF_PGMST_CTRL`, `NBIF_PGSLV_CTRL`, `NBIF_PG_MISC_CTRL`, `NBIF_MGCG_CTRL_LCLK`, and `NBIF_DS_CTRL_LCLK` define NBIF power-gating hysteresis/enables, idle hysteresis, D3-only and clock-permission policy, deep-sleep allow/exit override, reference-clock timing, medium-grain clock gating, LCLK clock-gating disables, and deep-sleep timer control.
  - `BIFC_Z10_CTRL0`, `BIFC_Z10_CTRL1`, and `BIFC_Z10_STATUS` define Z10 idle masks, fence acknowledge behavior, timeout, deep-sleep allow in power-gating, and full status reporting.
  - `BIFC_EARLY_WAKEUP_CNTL`, `NBIF_PWRBRK_REQUEST`, `OBFF_EMU_CFG`, and `DISCON_HYSTERESIS_HEAD_CTRL` expose smaller wake, power-break, OBFF emulation, and disconnect-hysteresis controls.
- SMN master and endpoint controls:
  - `SMN_MST_CNTL0` and `SMN_MST_CNTL1` define upstream and downstream SMN arbiter mode, zero-byte-enable read/write enable, post-mask enable, multi-transaction-ID disable, and error-response data behavior.
  - `SMN_MST_EP_CNTL1` through `SMN_MST_EP_CNTL5` repeat per-endpoint/per-function bitmaps across dev0 PF0-PF7, dev1 PF0-PF7, and dev2 PF0-PF7 for SMN post-mask enable, multi-transaction-ID disable, zero-byte-enable write/read enable, and error-response data disable.
- Virtual-wire, SHUB timeout, endpoint pending, and interrupt urgency controls:
  - `NBIF_SDP_VWR_VCHG_DIS_CTRL`, `NBIF_SDP_VWR_VCHG_RST_CTRL0`, `NBIF_SDP_VWR_VCHG_RST_CTRL1`, and `NBIF_SDP_VWR_VCHG_TRIG` define virtual-wire voltage-change disable, reset override enable/value, and trigger bits for endpoint functions F0-F7 plus SWDS P0.
  - `NBIF_VWIRE_CTRL` defines SMN/SDP virtual-wire reset delay, posted mode, and block level.
  - `NBIF_SHUB_TODET_*` registers define SHUB timeout detector enable, timer unit, timeout count, client SLVERR enables, client status, and sync-flood enables across primary and secondary 32-bit masks.
  - `EP0_INTR_URGENT_CAP`, `EP1_INTR_URGENT_CAP`, `EP2_INTR_URGENT_CAP`, and `EP_PEND_BLOCK_MSK` provide endpoint/function urgent capability and pending-block masks.
  - `BIF_SELFRING_BUFFER_VID` and `BIF_SELFRING_VECTOR_CNTL` define doorbell-monitor/RAS interrupt client IDs and vector control fields.
  - `NBIF_INTX_DSTATE_MISC_CNTL` and `NBIF_PENDING_MISC_CNTL` define INTx D-state check/deassert policy and pending miscellaneous controls.
- SION block:
  - `SION_CL0_*`, `SION_CL1_*`, and `SION_CL2_*` repeat full 64-bit split registers for read-response, write-response, and request burst target/time-slot values, plus request/data/read-response/write-response pool-credit allocations. Each 64-bit logical value is represented as `REG0` low 32 bits and `REG1` high 32 bits with full `0xFFFFFFFFL` masks.
  - `SION_CNTL_REG0` provides twenty clock-gating soft override bits for two LCLK control groups, and `SION_CNTL_REG1` defines livelock watchdog threshold and clock-gating off hysteresis bytes.
- RAS block:
  - `BIFL_RAS_CENTRAL_CNTL` and `BIFL_RAS_CENTRAL_STATUS` define central RAS controller event/interrupt/link-disable policy and status bits for L2C/C2L egress stalls, error events, controller receives, and link-disable receives.
  - `BIFL_RAS_LEAF0_CTRL` through `BIFL_RAS_LEAF2_CTRL` repeat identical per-leaf enable fields for error detection, poison/parity/recoverable event propagation, stall generation, debug injection, and RAS interrupt enable.
  - `BIFL_RAS_LEAF0_STATUS` through `BIFL_RAS_LEAF2_STATUS` repeat per-leaf receive/detect/generation/propagation/stall status fields.
  - `BIFL_IOHUB_RAS_IH_CNTL` and `BIFL_RAS_VWR_FROM_IOHUB` define IOHUB RAS IH interrupt enable and virtual-wire interrupt trigger bits.
- RCC downstream/downstream-port/endpoint PCIe controls:
  - `RCC_DWN_DEV0_1_DN_PCIE_RESERVED`, `RCC_DWN_DEV0_1_DN_PCIE_SCRATCH`, `RCC_DWN_DEV0_1_DN_PCIE_CNTL`, `RCC_DWN_DEV0_1_DN_PCIE_CONFIG_CNTL`, `RCC_DWN_DEV0_1_DN_PCIE_RX_CNTL2`, `RCC_DWN_DEV0_1_DN_PCIE_BUS_CNTL`, and `RCC_DWN_DEV0_1_DN_PCIE_CFG_CNTL` expose downstream reserved/scratch fields, hwinit write lock, unsupported-request reporting control, LTR-message handling, extended-tag override, FLR extend mode, PMI/completion-timeout policy, and hidden-register decode enables for PCIe Gen2-Gen5.
  - `RCC_DWNP_DEV0_1_PCIE_ERR_CNTL`, `RCC_DWNP_DEV0_1_PCIE_RX_CNTL`, `RCC_DWNP_DEV0_1_PCIE_LC_CNTL2`, and `RCC_DWNP_DEV0_1_LTR_MSG_INFO_FROM_EP` define downstream-port error reporting/clears, receive-error ignore/timeout controls, link-change notification disables, and full LTR message info from endpoint.
  - `RCC_EP_DEV0_1_EP_PCIE_SCRATCH`, `RCC_EP_DEV0_1_EP_PCIE_CNTL`, and `RCC_EP_DEV0_1_EP_PCIE_INT_CNTL` begin endpoint device 0 function/port 1 controls: scratch, unsupported-request reporting disable, malformed atomic-ops control, LTR-message UR handling, and interrupt enables for correctable/non-fatal/fatal/user/misc/power-state changes.
  - `RCC_EP_DEV0_1_EP_PCIE_INT_STATUS` starts at the end of the chunk. It defines status shifts for the same interrupt classes plus power-state-change F0, but only the first three masks are visible before the line range ends.

## Control Flow

There is no runtime control flow. The implicit flow is compile-time macro substitution by AMDGPU/NBIO register access code. Consumers use the `*_MASK` and `*__SHIFT` pairs to construct read-modify-write operations, field extraction, interrupt/status checks, and write-one-clear style updates where the hardware register semantics require them.

The file order is hardware-register order, not algorithmic order. Repeated families use fixed packing patterns: per-function single-bit maps often assign dev0 to bits 0-7, dev1 to bits 8-15, and dev2 to bits 16-23; two-bit or four-bit per-function fields use a similar stride. SION 64-bit values are represented as two adjacent 32-bit registers.

## State Model

The chunk describes hardware state addressable through NBIO register fields, not software-owned state. The state categories visible here include:

- Reset and power state for device 2 physical functions and NBIF ports, including FLR grace behavior and D3hot-to-D0 reset policy.
- Interrupt line polarity/enable, urgent interrupt capabilities, endpoint pending blocking, INTx D-state policy, and RAS/IH interrupt routing.
- DMA and host traffic control state: outstanding VC allocation, DMA attribute overrides, BME dummy responses, BME-low logs/clears, IDO/RO/SNR behavior, PASID check disable/status/error clear, and PCIe function/BDF override fields.
- Link, GSI, SDP, ATHUB, SMN, SION, and GMI/SST arbitration/credit state, including request/response VC allocation, disconnect hysteresis, and timeout detector state.
- Power-management state for NBIF power gating, slave idle hysteresis, MGCG/LCLK deep sleep, Z10 idleness/fencing/status, OBFF/wake behavior, and endpoint voltage-change virtual wires.
- Reliability and serviceability state for central/leaf RAS event detection, stall propagation, poison/parity/recoverable-event handling, debug injection enables, and event/status capture.
- RCC PCIe state for downstream, downstream-port, and endpoint control paths: hidden register decode, FLR extension, LTR/PMI handling, receive-error suppression, error-reporting clears, and endpoint interrupt enables/status.

The header does not encode access direction, reset values, volatility, lock ordering, write-one-clear behavior, or register address offsets. Those semantics must come from the matching address header, generated register tables, hardware documentation, or consumer code.

## Dependencies

- This chunk is useful only with the companion NBIO 7.11 address/offset header, likely `nbio_7_11_0_offset.h`, and with AMDGPU register helper macros that expect `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` names.
- It depends on surrounding chunks of the same header for complete register families. The start of `DEV2_PF3_FLR_RST_CTRL` and the remaining `RCC_EP_DEV0_1_EP_PCIE_INT_STATUS` masks are outside this line range.
- Runtime consumers likely live under AMDGPU NBIO, PCIe, virtualization/SR-IOV, RAS, power-management, and register-dump code. This chunk itself provides no include guards, inclusion ordering, or type checking beyond being part of the larger header.
- Hardware semantics are external. Fields named `*_CLR`, `*_STATUS`, `*_STS`, `*_EN`, `*_DIS`, and `*_MASK` may have different read/write behavior even though they all appear as plain numeric constants.
- Several fields share names that end in `_MASK`, producing macro names such as `BIFC_MISC_CTRL1__GMI_RDSIZED_REQATTR_MASK_MASK`, `NBIF_PG_MISC_CTRL__NBIF_PG_PCIE_NBIF_LD_MASK_MASK`, and `BIFC_Z10_CTRL0__BIFC_Z10_IDLE_MASK_MASK`. Consumers and tooling must distinguish the field name from the generated macro suffix.

## Risks

- Incorrect bit positions or masks would silently corrupt MMIO programming. The densest risk areas are repeated packed per-function fields, `BIFC_DMA_ATTR_OVERRIDE_*`, `BME_DUMMY_CNTL_*`, `SMN_MST_EP_CNTL*`, `EP_PEND_BLOCK_MSK`, and the SION credit/burst/timeslot registers.
- The chunk contains many visually repetitive generated blocks across devices, functions, virtual channels, and leaves. A generator or merge error could compile cleanly while changing the wrong device/function bit.
- Status and clear fields are indistinguishable at the C preprocessor level. For example, BME error clear bits, PASID error clear bits, RAS status bits, and RCC error clear bits need hardware-specific handling in consumers.
- Reserved/comment-only registers such as `BIF_DMA_MP4_ERR_LOG`, `BIF_PASID_ERR_LOG`, and `RCC_DWNP_DEV0_1_PCIE_LC_SPEED_CNTL` have no field macros in this line range. Tooling that expects every comment header to have macros may misclassify them.
- Full-width `0xFFFFFFFFL` masks and high-bit masks such as `0x80000000L` use an `L` suffix. Depending on compiler model and expression context, consumers should keep register values in unsigned 32-bit types to avoid sign-extension surprises in ad hoc code.
- The range begins and ends mid-family. A chunk-local analysis cannot prove completeness for `DEV2_PF3_FLR_RST_CTRL` or `RCC_EP_DEV0_1_EP_PCIE_INT_STATUS`.

## Unresolved Cross-Chunk References

- The preceding chunk should contain the first `DEV2_PF3_FLR_RST_CTRL` shift macros (`PF_CFG_EN`, `PF_CFG_FLR_EXC_EN`, `PF_CFG_STICKY_EN`, `PF_PRV_EN`, `PF_PRV_STICKY_EN`, and `FLR_GRACE_MODE/TIMEOUT`) before the visible `FLR_DMA_DUMMY_RSPSTS` and `FLR_HST_DUMMY_RSPSTS` fields.
- Earlier lines likely contain device 0, device 1, and device 2 PF0-PF2 FLR/D-state/D3hot-D0 reset families that mirror the visible device 2 PF3-PF6/PF0-PF6 definitions.
- Later chunks should contain the remaining `RCC_EP_DEV0_1_EP_PCIE_INT_STATUS` masks for user-detected, misc, power-state-change, and power-state-change F0 status, followed by endpoint RX, bus, config, LTR, and DPA fields hinted immediately after this range.
- The comment-only `BIF_DMA_MP4_ERR_LOG`, `BIF_PASID_ERR_LOG`, and `RCC_DWNP_DEV0_1_PCIE_LC_SPEED_CNTL` entries need neighboring address headers or later generated artifacts to determine whether they are intentionally fieldless registers or generation omissions.
- File-level synthesis should reconcile these masks with the matching address definitions and actual AMDGPU consumers to distinguish active driver ABI from generated-but-unused hardware definitions.
