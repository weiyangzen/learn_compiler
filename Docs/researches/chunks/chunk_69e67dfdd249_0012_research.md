# Chunk Research: chunk_69e67dfdd249_0012

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 26850-29289

## Scope

This chunk is a generated-style C preprocessor register-field definition segment for AMD NBIO 7.0 hardware. It contains only comment register markers and `#define` macros for bit shifts and masks. There are no functions, structs, enums, executable statements, or runtime branches in this range.

The slice starts inside the existing `BIFPLR6_0_PCIE_UNCORR_ERR_STATUS` register group, after several shift definitions from the prior chunk, and ends inside `IOMMU_L2MMIO0_IOMMU_MMIO_CNTRL_0`, before that register's mask definitions and before the rest of the IOMMU L2 MMIO register block.

## APIs And Macro Surface

The exposed API is the preprocessor naming contract:

`<REGISTER_NAME>__<FIELD_NAME>__SHIFT`

`<REGISTER_NAME>__<FIELD_NAME>_MASK`

Consumers combine these constants with register address/offset definitions from companion NBIO headers and AMDGPU register access helpers. This chunk defines field layouts across several address blocks and register families:

- `BIFPLR6_0_PCIE_*`: PCIe capability, AER, lane equalization, ACS, multicast, L1 PM substates, DPC, RP PIO, and ESM fields.
- `port_[a-d]_*`: debug decoder port address/data fields in `nbio_dbgu0_dbgudec`.
- `GDC0_*`: GDC/NGDC controls for SDP disconnection hysteresis, SHUB register request behavior, doorbell ranges, ATDMA arbitration, doorbell fencing, 64-bit doorbell support disables, and power-gating reset selection.
- `SYSHUB_MMREG_DIRECT_*`: SYSHUB direct MMREG fields for SOCCLK/SHUBCLK deep sleep, BGEN bypass/immediate controls, QoS controls, reset-on-FLR/link-reset behavior, WRR read/write weights, clock gating, idle status, timers, scratch/mask state, and NIC400 issuing override controls.
- `SION_*`: SION client bandwidth/credit configuration registers for CL0 through CL3, plus SION clock-gating override and livelock/hysteresis controls.
- `SHUB_*_RST` and reset controls: PF/VF FLR reset bits, link resets, hard/soft reset enables, SDP port reset, and RSMU reset timing controls.
- `GDC_RAS_LEAF[0-5]_CTRL`: replicated RAS leaf controls for poison/parity detection, error-event generation, stall behavior, local reporting, received/sent event status, and egress stall state.
- `IOMMU_L2MMIO0_IOMMU_MMIO_*`: beginning of IOMMU L2 MMIO device table, command buffer, event log, and control register fields.

## Control Flow Encoded By Fields

There is no C control flow in this chunk, but many fields encode hardware control flows:

- PCIe AER control follows status/mask/severity/reporting patterns: uncorrectable/correctable error status bits, corresponding masks, severity selectors, root error command bits, root error status bits, source IDs, and header/prefix log registers.
- PCIe extended capabilities are linked by `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields for Secondary PCIe, ACS, DPC, and ESM capability headers.
- DPC control/status fields describe containment flow: trigger enable, software trigger, interrupt enable/status, trigger reason, RP busy state, first-error pointer, and source ID.
- RP PIO fields repeat the same CFG/IO/MEM unsupported-request, completer-abort, and completion-timeout categories across status, mask, severity, system-error, exception, header-log, implementation-specific-log, and prefix-log registers.
- ESM capability fields enumerate supported equalization/speed modes from 8.0G through 28.0G, plus ESM enable and Gen3/Gen4 data-rate selection.
- SYSHUB clock and QoS fields encode power-management and arbitration policy: deep-sleep allow bits per HST/DMA client, deep-sleep timers, MGCG enable/mode/hysteresis/disables, QoS min/max/static overrides, and read/write WRR weights.
- Reset fields encode hardware reset sequencing at multiple scopes: device/PF FLR, PF0 VF FLR, link reset, hard reset, soft reset, SDP port reset, and RSMU soft-reset cycle timing.
- RAS leaf controls encode error handling flow for poison and parity events: detect enable, error-event enable, stall enable, local report enable, received/sent status, and egress stall.
- IOMMU fields at the chunk tail encode setup of device table base/size, command ring base/length, event log base/length, and the beginning of global enable/interrupt/logging controls.

## State Represented

This chunk models hardware-visible state rather than software-owned data structures:

- PCIe AER/DPC state: error status, masks, severity policy, root error reporting enables, root status, error source IDs, TLP header/prefix logs, ACS capability/control, multicast addressing/blocking/overlay state, L1 PM substate capability/control, and DPC containment status.
- PCIe link/equalization state: Link Control 3 equalization request, lane error status, and per-lane downstream/upstream equalization control values for lanes 0 through 15.
- ESM state: vendor/capability headers, minimum time in electrical idle, enable state, Gen3/Gen4 selected rates, and dense per-rate capability bits.
- Debug/GDC state: four debug read ports with index/read-enable/data halves; NGDC SDP, SHUB request behavior, doorbell ranges, ATDMA arbitration weights, doorbell fence enable, doorbell format support disables, and GDC power-gating reset selection.
- SYSHUB state: client deep-sleep eligibility, timers, BGEN behavior, DMA/HST client QoS and reset behavior, transaction-idle status, HP timer, MGCG settings, scratch/mask registers, and NIC400 read/write issuing overrides.
- SION state: 64-bit burst-target, time-slot, and pool-credit allocation fields for read response, write response, request, data, and credit pools across CL0 through CL3, plus SION clock override and livelock watchdog thresholds.
- SHUB reset/RAS state: PF and VF FLR request bits, link reset request bits, hard/soft reset enables, reset timing controls, and six replicated RAS leaf control/status registers.
- IOMMU setup state: low/high base address pieces and size/length selectors for device table, command buffer, and event log, plus the first global control shifts.

## Dependencies

Visible direct dependencies are only the C preprocessor and inclusion by other C/C header files. The macros rely on external context:

- Register address/offset macros for the same register names, likely in paired NBIO 7.0 offset/header files.
- AMDGPU register access helpers that apply masks and shifts for read/modify/write operations.
- Hardware sequencing rules for PCIe AER, ACS, L1 PM substates, DPC, ESM, doorbells, SYSHUB QoS/clock gating, SION credit programming, reset controls, RAS, and IOMMU enablement.
- PCIe architectural definitions for AER, ACS, L1 PM substates, DPC, and capability-list fields.
- AMD hardware documentation or generated register databases for reserved-field behavior and reset defaults.

## Risks And Sharp Edges

- The chunk starts and ends mid-register group. `BIFPLR6_0_PCIE_UNCORR_ERR_STATUS` is incomplete at the beginning, and `IOMMU_L2MMIO0_IOMMU_MMIO_CNTRL_0` is incomplete at the end.
- These are untyped preprocessor constants. A misspelled but existing macro from another replicated lane/client/register block can compile while targeting the wrong bit.
- Many fields expose hardware status, clear, trigger, enable, mask, severity, and reset semantics in the same generated style. Generic read/modify/write code must avoid writing one-shot trigger/reset bits or reserved bits accidentally.
- Reserved fields are mechanically defined with shifts and masks. Their presence does not imply they are safe software controls.
- DPC, AER, RP PIO, RAS, and IOMMU registers are sensitive error-handling paths. Incorrect mask/severity/enable programming can hide faults, change fatal/nonfatal classification, trigger containment, or disrupt DMA translation.
- SYSHUB clock-gating, QoS, WRR, and NIC400 issuing override fields can affect fabric progress and performance. Bad settings may cause starvation, livelock-like symptoms, or failures during FLR/link-reset flows.
- SION burst/time-slot/credit fields are full 64-bit logical values split into two 32-bit registers. Consumers must preserve low/high ordering and update sequencing.
- Reset fields are broad in scope. PF/VF FLR, link reset, hard reset, soft reset, and SDP port reset bits must be coordinated with active clients and hardware idle state.

## Unresolved Cross-Chunk References

- Lines before 26850 are needed to complete `BIFPLR6_0_PCIE_UNCORR_ERR_STATUS`, including its register marker and earlier status shift/mask fields.
- Lines after 29289 are needed to complete `IOMMU_L2MMIO0_IOMMU_MMIO_CNTRL_0`, including masks for the visible control shifts and the remainder of the IOMMU L2 MMIO register block.
- Register offset/address definitions are outside this chunk, so this report cannot confirm concrete MMIO addresses.
- Active Linux AMDGPU call sites are outside this chunk, so this report cannot determine which of these generated macros are actually used by the driver.
- Reset defaults, write-one-to-clear behavior, read-only/write-only restrictions, and reserved-bit requirements are not encoded by these names alone and require hardware documentation or surrounding driver usage.
