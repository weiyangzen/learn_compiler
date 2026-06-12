# Chunk Research: chunk_0f2b73c6c60d_0021

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`
Line range: 49215-51647

## Scope

This chunk is a generated AMD NBIO 7.11.0 register shift/mask header slice. It contains only preprocessor constants and register-group comments; there are no functions, structs, enums, runtime branches, or direct MMIO accessors in this range.

The exported API surface is the set of `#define` names of the form:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Consumers use these constants with register offsets defined elsewhere to pack, extract, clear, or test individual NBIO/PCIe fields.

## Register Families Covered

### DEV2 EPF6 PCIe Configuration and Capability Fields

Lines 49215-49929 continue and complete a large `BIF_CFG_DEV2_EPF6_0_*` section. The chunk starts in the middle of `BIF_CFG_DEV2_EPF6_0_LINK_CNTL`, then defines masks and shifts for:

- PCIe link status/control and Link Capabilities 2 registers.
- Device Capabilities/Control/Status 2 fields including completion timeout, ARI forwarding, atomic operations, IDO, LTR, OBFF, end-to-end TLP prefix handling, emergency power reduction, and FRS support.
- MSI and MSI-X capability structures: capability IDs, next pointers, message control, address/data payload fields, masks, pending bits, table BIR/offset, and PBA BIR/offset.
- SATA capability and indirect data port fields.
- Vendor-specific extended capability header and scratch fields.
- Advanced Error Reporting fields for uncorrectable/correctable status, mask, severity, ECRC control, first error pointer, and TLP/header logs.
- BAR enhanced capability control for BAR1 through BAR6, including fixed size and resize BAR size fields.
- Power Budgeting, Dynamic Power Allocation, ACS, PASID, ARI, and RTR capability fields.

These definitions model PCIe configuration-space state for device 2, endpoint function 6. The macros do not encode register addresses or access policy; they only describe bit layouts.

### RCC Port Decode Blocks

Lines 49932-50646 define RCC port-decode field layouts for NBIF0 endpoint/downstream/downstream-port blocks for devices 0, 1, and 2.

Common endpoint (`RCC_EP_*`) field groups include:

- Scratch and reserved full-width fields.
- Endpoint PCIe control bits for unsupported-request error reporting, malformed atomic operations, and ignoring LTR-message UR conditions.
- Interrupt enable and status bits for correctable, non-fatal, fatal, user-detected, miscellaneous, and power-state-change conditions.
- RX controls for max payload, traffic class, completion timeout, prefix, PASID, non-PASID UR, and TPH handling.
- Hidden register decode enables for base, Gen2, Gen3, Gen4, and Gen5 registers.
- LTR transmit controls for snooped/non-snooped values, requirements, PM non-D0 message suppression, reset on DL down, flow-control checks for L1, and D-state write-data mode.
- DPA capability/control/substate power allocation fields.
- TX controls for snoop/no-snoop and relaxed-ordering overrides, TPH disable per function, and requester ID bus/device/function composition.
- Error reporting disable and immediate error-message control.

Common downstream (`RCC_DWN_*`) and downstream-port (`RCC_DWNP_*`) field groups include:

- Hardware-init write lock, unsupported-request reporting disable, and LTR-message UR ignore controls.
- Extended-tag override and FLR extend mode controls.
- Immediate PMI disable and AER completion-timeout relaxed-ordering disable controls.
- Hidden register decode enables by PCIe generation.
- Error reporting disable, immediate error-message send, and clear bits for received correctable/non-fatal/fatal error state.
- RX controls for payload, traffic class, completion timeout, short prefix, and RCB FLR timeout behavior.
- Link-control notification disable bits and full-width LTR message information from endpoint.

The device 0 names use a `_DEV0_0_` infix, while device 1 and device 2 names mostly use `_DEV1_` and `_DEV2_` without the extra `_0_`. Consumers must match the exact generated macro names.

### RCC Strap Fields

Lines 50649-50680 cover strap state for:

- `RCC_STRAP0_RCC_DEV0_EPF0_STRAP0`: device ID, major/minor/ATI revision, function enable, legacy device type enable, and D1/D2 support for device 0 function 0.
- `RCC_DEV0_EPF5_STRAP4`: atomic 64-bit enable, atomic enable, FLR enable, PME support, interrupt pin, and AUX power support for device 0 function 5.

These are hardware strap/configuration source fields. Driver code should treat them as hardware policy inputs unless surrounding documentation confirms write semantics.

### BIF Reset, Interrupt, D-State, and FLR Control

Lines 50682-51647 define the beginning and most of the `nbio_nbif0_bif_rst_bif_rst_regblk` mask section:

- `HARD_RST_CTRL` controls reset enables for DSPT, endpoint config/private/sticky domains, SDP port reset, SION AON reset, core sticky reset, and core reset.
- `SELF_SOFT_RST` and `SELF_SOFT_RST_2` expose per-instance soft reset bits for DSPT/endpoint domains and GMISP0 SDP port reset.
- `BIF_GFX_DRV_VPU_RST`, `BIF_RST_MISC_CTRL`, `BIF_RST_MISC_CTRL2`, and `BIF_RST_MISC_CTRL3` define assorted reset plumbing, dummy-response, reset island, strap-change, interrupt-disable, and reset-throttle fields.
- `DEV0_PF0_FLR_RST_CTRL` through `DEV0_PF7_FLR_RST_CTRL`, `DEV1_PF0_FLR_RST_CTRL`, `DEV1_PF1_FLR_RST_CTRL`, and `DEV2_PF0_FLR_RST_CTRL` through the beginning of `DEV2_PF3_FLR_RST_CTRL` define per-function FLR reset behavior.
- `BIF_INST_RESET_INTR_STS` and matching mask register define endpoint link-reset and driver reset interrupt bits.
- `BIF_PF_FLR_INTR_STS`, `BIF_D3HOTD0_INTR_STS`, `BIF_POWER_INTR_STS`, and `BIF_PF_DSTATE_INTR_STS` expose status bits for FLR, D3hot-to-D0, PME turn-off, port D-state, and per-function D-state interrupts.
- Matching `*_INTR_MASK` groups define mask bits for the same interrupt domains.
- `BIF_PF_FLR_RST` exposes per-function FLR reset bits for DEV0 PF0-PF7, DEV1 PF0-PF1, and DEV2 PF0-PF6.
- `BIF_DEV0_PF*_DSTATE_VALUE` and `BIF_DEV1_PF*_DSTATE_VALUE` define target D-state, need-D3-to-D0-reset, and acknowledged D-state fields.
- `DEV*_PF*_D3HOTD0_RST_CTRL` groups define per-function D3hot-to-D0 reset enables for config, FLR exception, sticky config, private, and sticky private domains.

`DEV1_PF1_FLR_RST_CTRL` is notably wider than the common PF FLR control layout. It includes VF, soft-PF, VF-to-VF, FLR-twice, and `SOFT_PF_PFCOPY_PRV_EN` controls in addition to the common PF config/private and grace/dummy-response fields.

## Control Flow

There is no runtime control flow in this chunk. The effective control flow appears only in downstream code that:

1. Reads a register value via a register-address macro from another header.
2. Extracts a field with the corresponding `*_MASK` and `*_SHIFT`.
3. Writes a modified value back, often using read-modify-write helpers.

Because the header is macro-only, correctness depends on consumers pairing the right register-address macro with the right shift/mask macro and preserving reserved or unrelated bits during writes.

## State and Side Effects Represented

Although the header has no side effects by itself, many represented fields are hardware state or hardware control:

- Link status, training, data-link active state, equalization state, DRS messages, and downstream component presence.
- Interrupt enable/status/mask state for PCIe errors, reset events, FLR, D3hot-to-D0, power, and D-state transitions.
- PCIe error status/mask/severity state for AER.
- Power-management and latency-related state for LTR, DPA, PME, D-states, and dynamic power substate allocation.
- Reset controls for hard reset, self soft reset, PF FLR reset, D3hot-to-D0 reset, and per-domain sticky/private/config reset behavior.
- Security/isolation related controls for ACS, PASID, ARI, atomic operations, TPH, IDO, and prefix/PASID error handling.

Writes to reset, interrupt status, error clear, or mask fields can affect device availability, error reporting, and power-state transitions. This chunk does not document write-one-to-clear versus read/write semantics; those semantics must come from the register spec or driver usage.

## Dependencies

Direct compile-time dependencies are minimal:

- The file must be included by C sources or other headers before macro use.
- Register address definitions for the same NBIO 7.11.0 block are expected in companion generated headers, likely the corresponding offset/header file for `nbio_7_11_0`.
- Higher-level bitfield helper macros or inline functions in AMDGPU code are expected to consume these `*_SHIFT` and `*_MASK` constants.

Semantic dependencies include:

- PCIe base and extended capability layout conventions.
- AMD NBIO/NBIF register documentation for access width, read/write permissions, sticky behavior, status-clearing behavior, and reserved-bit requirements.
- Cross-register coordination between status and mask registers, especially `*_INTR_STS` and matching `*_INTR_MASK` definitions.
- Cross-register coordination between reset request/control registers and D-state/FLR status reporting.

## Risks and Footguns

- The chunk begins mid-register at `BIF_CFG_DEV2_EPF6_0_LINK_CNTL`; earlier fields in the same register are outside this chunk. A per-file summary must merge with the previous chunk to reconstruct the complete register field set.
- The chunk ends mid-register at `DEV2_PF3_FLR_RST_CTRL`; masks and later fields for that register continue after this slice.
- Repeated generated layouts across DEV0/DEV1/DEV2 are similar but not identical. Device 0 macro names include `_DEV0_0_` in many RCC groups, while device 1/2 names do not.
- Status, mask, and clear fields use similar names. For example, AER error `STATUS`, `MASK`, and `SEVERITY` groups share bit positions but have different semantics.
- Several field names include `MASK` as part of the hardware field name, producing constants with double `MASK_MASK` suffixes. This is expected generated naming, not a typo.
- Many constants use signed-looking `L` literals and high-bit values such as `0x80000000L`. Consumers should use unsigned register-value types to avoid sign-extension or comparison surprises.
- Full-width fields such as scratch, reserved, header logs, TLP prefix logs, MSI masks, and LTR message info use `0xFFFFFFFFL`; writes to reserved/full-width fields require external confirmation.
- Reset and FLR controls can disrupt PCIe functions. Incorrect writes can reset config/private/sticky domains, suppress or force dummy responses, or change grace-timeout behavior.
- Interrupt status and mask registers are aligned by bit position but not always by device count. Some FLR/D3hot groups cover DEV2 PF0-PF6, while D-state groups include DEV2 PF7.

## Unresolved Cross-Chunk References

- Lines before 49215 contain the start of `BIF_CFG_DEV2_EPF6_0_LINK_CNTL` and likely earlier DEV2 EPF6 PCIe capability definitions.
- Lines after 51647 contain the remainder of `DEV2_PF3_FLR_RST_CTRL` and likely further DEV2 PF reset/D-state definitions.
- Register address macros are not present in this chunk and must be resolved from companion `nbio_7_11_0` register offset headers.
- Runtime users of these macros are outside this header. A merged source-file report should search AMDGPU NBIO and reset code for `BIF_PF_FLR_*`, `DEV*_PF*_FLR_RST_CTRL`, `RCC_EP_*`, and `BIF_CFG_DEV2_EPF6_0_*` references to determine actual read/write ordering and clearing semantics.
