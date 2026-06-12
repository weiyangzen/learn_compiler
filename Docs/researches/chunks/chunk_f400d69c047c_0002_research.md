# Chunk Research: chunk_f400d69c047c_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_1_sh_mask.h` lines 2923-5621.

## Scope

This chunk is a generated-style AMD NBIF 6.1 register bitfield header slice. It contains C preprocessor macros only: 1,793 `__SHIFT` definitions followed by 363 `__MASK` definitions. There are no functions, structs, runtime branches, or storage objects in this range. The APIs exposed by the chunk are the macro names and constants used by driver code to compose, extract, and test hardware register fields.

The chunk starts mid-address-block in the tail of `bif_bx_pf_BIFPFVFDEC1`, then spans complete or partial address blocks for RCC PF/VF decode, Syshub indirect access, RCC straps, BIF reset, BIF miscellaneous controls, BIF RAS, RCC PFC, MSI-X table/PBA, Syshub indirect registers, and the beginning of BIF config-space mask definitions for device 0 endpoint function 0.

## API Surface

The public interface is a flat macro namespace with names of the form:

- `<REGISTER>__<FIELD>__SHIFT` for bit positions used when shifting a field value into or out of a register.
- `<REGISTER>__<FIELD>__MASK` for bit masks used to isolate fields.

Major register families visible in this chunk:

- Tail of `bif_bx_pf_BIFPFVFDEC1`: doorbell GPA aperture base/control, HDP coherency flush controls, GPU HDP flush request/done bits for CP0-CP9 and SDMA0-1, BIF transaction pending bits, mailbox transmit/receive buffers, mailbox control/interrupt enables, and VM/HV mailbox fields.
- `rcc_pf_0_BIFPFVFDEC1`: RCC doorbell aperture enable, configured memory size/reserved fields, and IOV function identifier / IOV enable.
- `syshub_mmreg_ind_syshubdec`: `SYSHUB_INDEX` and `SYSHUB_DATA` indirect register access fields.
- `rcc_strap_rcc_strap_internal`: port strap and endpoint-function strap fields for device 0 and device 1. These define PCIe capability, identity, class code, BAR aperture, SR-IOV, MSI/MSI-X, ACS/AER/ARI, atomic op, power management, VC, FLR, and reset-related straps.
- `bif_rst_bif_rst_regblk`: hard/software/self reset enables, driver mode reset controls, reset miscellaneous timing and policy, FLR idle/status/mask/reset bits, D3hot-to-D0 status and reset controls, and D-state target/ack fields.
- `bif_misc_bif_misc_regblk`: scratch and interrupt line fields, outstanding VC allocation, miscellaneous BIFC policy controls, BME error logging, DMA attribute overrides, NBIF vwire controls, MGCG/deep-sleep controls, SMN master controls, SDP vwire controls, performance counter controls/counters, and self-ring vector/buffer fields.
- `bif_ras_bif_ras_regblk`: RAS leaf controls for poison/parity detection, error event generation, stall behavior, received/sent/error-detected status, IOHUB RAS interrupt enable, and IOHUB-triggered vwire interrupt.
- `rcc_pfc_amdgfx_RCCPFCDEC` and `rcc_pfc_amdgfxaz_RCCPFCDEC`: duplicated PFC/LTR, PME restore, sticky error restore, TLP header/prefix restore, and auxiliary power override fields for two function/config contexts.
- `pciemsix_amdgfx_MSIXTDEC` and `pciemsix_amdgfx_MSIXPDEC`: MSI-X table entries for vectors 0-31, each with low/high message address, message data, and control mask bit, plus pending bit array shift.
- `syshub_mmreg_ind_syshubind`: Syshub deep-sleep and clock-gating fields for SOCCLK and SHUBCLK, bgen bypass/immediate-enable controls, DMA QoS controls, DMA client reset/QoS/WRR weights, transaction-idle bits for VF0-VF15/PF, timer, and scratch.
- `bif_cfg_dev0_epf0_bifcfgdecp`: start of `__MASK` definitions for PCI config-space and PCIe extended capabilities: vendor/device ID, command/status, class/revision/header/BIST, BARs, subsystem IDs, PM capability/status, PCIe capability, device/link capabilities and control/status, MSI/MSI-X, vendor-specific caps, virtual channels, serial number, AER status/mask/severity/logs/root error reporting, and resizable BAR capability/control masks through BAR3.

## Control Flow

There is no executable control flow in this chunk. The effective control flow is in downstream driver code that includes this header and uses these constants with register access helpers. Typical use patterns inferred from the macro shape are:

- Write control bits: `(value << REGISTER__FIELD__SHIFT) & REGISTER__FIELD__MASK`.
- Read fields: `(reg & REGISTER__FIELD__MASK) >> REGISTER__FIELD__SHIFT`.
- Poll status/idle bits such as BIF transaction pending, FLR idle, Syshub transaction idle, HDP flush done, D-state ack, PCIe link status, and AER status.
- Trigger hardware actions by setting fields such as HDP flush request, mailbox valid/ack, FLR reset bits, vwire triggers, performance counter reset bits, PME/aux power overrides, and PCIe capability controls.

## State Represented

Although the file stores no C state, the macros describe externally visible hardware state:

- PCIe endpoint identity and capabilities: vendor/device IDs, class code, subsystem IDs, BAR aperture sizing, ROM aperture, PM/PCIe/MSI/MSI-X/VC/AER/resizable BAR capabilities.
- Reset and power state: hard reset, soft reset, self reset, link reset, FLR, D3hot-to-D0 transitions, PME turnoff, D-state target and acknowledgement, and strap reload timing.
- Virtualization state: PF0-PF7 and VF0-VF15 reset/interrupt/idle fields, SR-IOV-related strap fields, IOV enable/function identifier, PF/VF mailbox and MSI-X vector state.
- Error and reliability state: BME low error logs, atomic unsupported-request logs, PCIe AER correctable/uncorrectable status/mask/severity, RAS poison/parity controls, root error status/source IDs, TLP header/prefix logs.
- Fabric and memory ordering policy: outstanding VC allocation, DMA relaxed ordering/IDO/no-snoop override fields, SMN posted/zero-byte/multi-transaction controls, GSI/SDP/HST arbitration controls, QoS static overrides and WRR weights.
- Interrupt and messaging state: legacy interrupt line polarity/enable, mailbox valid/ack, MSI/MSI-X table fields, MSI-X PBA pending bits, RAS IH interrupt, self-ring interrupt controls.
- Clock/power gating: NBIF MGCG, LCLK deep sleep, Syshub SOCCLK/SHUBCLK deep sleep, clock gating timers, and bgen enhancement controls.

## Dependencies

This chunk depends on the rest of the generated AMDGPU register header set for a complete usable interface:

- Matching register address macros are expected in companion `*_offset.h` or same-family address headers. This file only gives shifts and masks.
- The earlier and later parts of `nbif_6_1_sh_mask.h` provide adjacent fields and the rest of the mask/shift pairs.
- Downstream C code must provide register read/write helpers, usually AMDGPU/NBIF helper macros/functions that combine offsets with these field constants.
- Hardware semantics come from NBIF/PCIe/RCC/Syshub specifications; the macro names expose intent but not reset values, side effects, access permissions, or write-one-to-clear behavior.

## Risks

- Chunk-boundary incompleteness: line 2923 starts after the `BIF_ATOMIC_ERR_LOG` register comment and omits earlier `bif_bx_pf_BIFPFVFDEC1` fields from the same address block. Line 5621 stops after `PCIE_BAR3_CNTL`; masks for BAR4/BAR5/BAR6 and later power-budget fields continue in the next chunk.
- Shift/mask split: most registers before line 5151 have only `__SHIFT` macros in this chunk. Their matching `__MASK` macros are outside this range, except for the PCI config mask section beginning at line 5154.
- Generated macro namespace is global and untyped. Duplicate common register names such as `COMMAND`, `STATUS`, `DEVICE_CNTL`, and `LINK_STATUS` can collide conceptually with other headers if include discipline is weak.
- Hardware control fields are safety-sensitive. Incorrect bit positions for reset, FLR, BME, DMA attribute override, AER mask/severity, or doorbell/HDP flush controls can cause hangs, lost interrupts, stale memory visibility, or misreported PCIe capabilities.
- Several field names encode write/clear or trigger behavior (`CLEAR_*`, `*_TRIG`, reset bits, performance counter reset bits), but the header does not document whether writes are level, pulse, sticky, read-clear, or write-one-to-clear.
- Strap fields define advertised PCIe capabilities. Misusing them outside initialization or emulation paths can make software expose unsupported PCIe behavior such as ACS, AER, ARI, atomics, LTR, VC, FLR, MSI-X, or resizable BAR.

## Unresolved Cross-Chunk References

- Previous chunk: contains the beginning of `bif_bx_pf_BIFPFVFDEC1`, including the `BIF_BME_STATUS` and first `BIF_ATOMIC_ERR_LOG` lines immediately before this range, plus earlier endpoint strap fields for device 0 function 1.
- Previous or later chunks: matching `__MASK` definitions for the `__SHIFT` registers in lines 2923-5151 are not visible here unless generated elsewhere in the same file.
- Next chunk: continues `bif_cfg_dev0_epf0_bifcfgdecp` mask definitions with `PCIE_BAR4_CAP`, `PCIE_BAR4_CNTL`, `PCIE_BAR5_CAP`, `PCIE_BAR5_CNTL`, `PCIE_BAR6_CAP`, `PCIE_BAR6_CNTL`, and later PCIe power-budget and additional config capability masks.
- Companion headers: register offsets, base addresses, default/reset values, and access attributes are outside this chunk and must be correlated before changing driver behavior.
