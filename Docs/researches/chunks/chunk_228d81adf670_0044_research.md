# Chunk Research: chunk_228d81adf670_0044

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 105873-108292

## Scope and Role

This chunk is a generated AMD NBIO 2.3 register bitfield header segment. It contains only C preprocessor constants: `__SHIFT` values and matching `_MASK` values for PCI/PCIe configuration-space fields under `BIF_CFG_DEV0_EPF0_VF*_1` virtual-function register blocks.

The visible range starts at the final mask of `BIF_CFG_DEV0_EPF0_VF10_1_DEVICE_CAP`, continues through the rest of the VF10 PCIe capability and enhanced capability definitions, then covers complete VF11 and VF12 config blocks, and finally covers the beginning and middle of VF13 through the shift definitions for `BIF_CFG_DEV0_EPF0_VF13_1_PCIE_UNCORR_ERR_STATUS`. It ends before that VF13 uncorrectable-error status register's mask definitions.

This file does not implement executable driver logic. Its role is to provide stable symbolic bit positions and masks used by AMDGPU/NBIO code when composing, updating, or decoding MMIO or configuration-space register values for SR-IOV-style virtual functions.

## Visible API Surface

- The chunk begins with `BIF_CFG_DEV0_EPF0_VF10_1_DEVICE_CAP__FLR_CAPABLE_MASK`, completing a register group whose shift definitions and earlier masks are outside this chunk.
- For `VF10_1`, the visible complete groups cover:
  - PCIe Device Control and Status: correctable/non-fatal/fatal/unsupported-request reporting enables, relaxed ordering, payload size, extended tag, no-snoop, read request size, function-level reset initiation, pending transactions, and error-status bits.
  - Link Capability, Link Control, and Link Status: link speed/width, ASPM/power-management fields, L0s/L1 latency, clock power management, surprise-down and data-link active reporting, retraining, common clock, autonomous bandwidth interrupts, DRS signaling, current negotiated link state, and link training/activity status.
  - Device Capability 2, Device Control 2, Status 2, Link Capability 2, Link Control 2, and Link Status 2: completion timeout, ARI, AtomicOps, IDO, LTR, OBFF, ten-bit tags, TLP prefix handling, emergency power reduction, FRS, supported link speed vectors, crosslink/RTM/DRS support, compliance mode, de-emphasis, equalization status, and downstream component presence.
  - MSI and MSI-X capability registers: capability list headers, MSI enable/multiple-message/64-bit/per-vector-mask fields, message address/data/mask/pending registers, MSI-X table size/function-mask/enable fields, and table/PBA BIR plus offset fields.
  - Vendor-specific and AER enhanced capability headers: capability ID, version, next pointer, VSEC ID/revision/length, and two scratch registers.
  - AER status/control logs: uncorrectable error status, mask, severity, correctable error status/mask, advanced error capability control, four TLP header logs, and four TLP prefix logs.
  - ATS and ARI enhanced capability groups: ATS capability/control fields for invalidate queue depth, page-aligned request, global invalidate, STU, ATC enable; ARI capability/control fields for MFVC/ACS function groups, next function number, and function group selection.
- The `VF11_1` block starts at `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf11_bifcfgdecp` and is complete within this chunk. It includes the standard PCI header fields (`VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, revision/class/header/BIST, BAR1-BAR6, CIS pointer, subsystem adapter ID, ROM base, capability pointer, interrupt line/pin, min grant, max latency) followed by the same PCIe, MSI/MSI-X, VSEC, AER, ATS, and ARI groups described for VF10.
- The `VF12_1` block starts at `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf12_bifcfgdecp` and is also complete within this chunk. It repeats the same standard PCI header, PCIe capability, interrupt capability, vendor-specific, AER, ATS, and ARI surface with `VF12_1` prefixes.
- The `VF13_1` block starts at `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf13_bifcfgdecp`. The visible portion covers the standard PCI header, PCIe capability, Device/Link capability and control groups, MSI/MSI-X groups, vendor-specific enhanced capability groups, and the shift definitions for `PCIE_UNCORR_ERR_STATUS`. The matching uncorrectable-error status masks and later VF13 AER/ATS/ARI groups continue after the requested range.

## Control Flow

There is no runtime control flow in this chunk. Consumers include this header and use the macros as compile-time constants.

The implied use pattern is:

1. Select the target register address from the companion NBIO offset header.
2. Use `REGISTER__FIELD__SHIFT` to position a field value or to normalize an extracted value.
3. Use `REGISTER__FIELD_MASK` to isolate, clear, or preserve the target bits during a register read-modify-write operation.
4. Apply the resulting value through AMDGPU/NBIO register or PCI config access helpers outside this header.

The repeated VF10-VF13 blocks encode structural control relationships rather than C branches. For example, a VF reset path may test `FLR_CAPABLE` and write `INITIATE_FLR`; an interrupt setup path may program MSI/MSI-X fields; an AER path may read status bits, apply masks/severity, and inspect header or TLP-prefix logs.

## State Model

- All represented state is hardware-visible register state. The header itself stores no C data and performs no side effects.
- Macro names follow the generated convention `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. This convention is part of the API consumed by register helper macros and by code that avoids hard-coded bit constants.
- The major state namespace is partitioned by virtual-function instance: trailing prefixes `VF10_1`, `VF11_1`, `VF12_1`, and `VF13_1` describe parallel PCIe configuration layouts for separate virtual functions.
- Standard PCI config state includes command/status enables, class/revision identity, BARs, subsystem IDs, ROM base, capability list pointer, and legacy interrupt fields.
- PCIe operational state includes device/link capabilities, controls, status, reset trigger bits, link training/negotiation status, completion-timeout and LTR controls, ARI/ATS capability state, and TLP prefix or AtomicOp policy bits.
- Interrupt state includes MSI/MSI-X enablement, message address/data registers, per-vector mask/pending state, MSI-X table metadata, and PBA metadata.
- Error-reporting state includes AER uncorrectable/correctable status, masks, severities, ECRC capability/control, first-error pointer, multi-header log controls, and header/prefix log storage.
- Several fields are full-register payloads, such as BARs, MSI masks/pending registers, message address high registers, vendor-specific scratch registers, TLP header logs, and TLP prefix logs.

## Dependencies and Integration Points

- This chunk depends on companion NBIO register-offset/address headers for the actual register addresses. This file supplies bit positions only.
- The macros are intended to be used with AMDGPU/NBIO register access helpers and PCIe configuration logic outside the chunk.
- The definitions mirror PCI, PCI Express Capability, MSI, MSI-X, PCIe Advanced Error Reporting, ATS, ARI, and vendor-specific enhanced capability layouts. Driver code must preserve the semantic differences between status, mask, severity, enable, capability, and log registers even though they are all just constants here.
- The virtual-function naming suggests integration with SR-IOV or virtualized GPU paths where the driver or firmware exposes multiple VF configuration spaces.
- AER definitions integrate with error detection, interrupt handling, recovery, and diagnostic logging code.
- ATS/ARI definitions integrate with IOMMU/address-translation and extended function-numbering behavior, but the policy and sequencing are outside this generated header.

## Risks and Invariants

- A wrong shift or mask silently targets the wrong hardware bit. The risk is amplified by the mechanically repeated VF10-VF13 blocks, where a generator or copy error can affect only one VF instance while leaving adjacent instances apparently correct.
- The chunk has two incomplete boundary registers: it starts with the final `VF10_1_DEVICE_CAP` mask and ends before the `VF13_1_PCIE_UNCORR_ERR_STATUS` masks. Any per-register consumer or documentation merger must combine adjacent chunks to avoid treating those groups as complete.
- Fields ending in names such as `_MASK_MASK` are intentional because the field name itself is `*_MASK` and the generated suffix adds another `_MASK`. Tooling must not collapse these identifiers.
- Status, mask, severity, acknowledge, enable, and control fields with similar names have different hardware semantics. A consumer that writes a status bit as though it were an enable bit, or uses a mask register constant against a status register, can lose error information or leave error reporting disabled.
- Reset and link-control fields such as `INITIATE_FLR`, `RETRAIN_LINK`, compliance mode, autonomous speed/width disable, and de-emphasis controls can disrupt a VF or link if used outside the required hardware sequencing.
- MSI/MSI-X fields mix capability metadata, enables, function mask, table location, PBA location, message address/data, pending state, and vector masks. Incorrect read-modify-write handling can misroute interrupts or leave vectors masked.
- Full-width `0xFFFFFFFFL` masks should be treated as unsigned 32-bit register masks by consumers; signed interpretation can produce confusing comparisons or casts on some paths.
- Capability list `NEXT_PTR` and enhanced capability `NEXT_PTR` fields are structural links through PCI/PCIe config space. Incorrect values would break capability discovery, but this chunk only names the fields and does not validate list topology.

## Unresolved Cross-Chunk References

- Lines before 105873 contain the start of `BIF_CFG_DEV0_EPF0_VF10_1_DEVICE_CAP`, including its comment, shift definitions, and earlier masks.
- Lines after 108292 contain the `BIF_CFG_DEV0_EPF0_VF13_1_PCIE_UNCORR_ERR_STATUS` mask definitions and likely continue with VF13 AER mask/severity, correctable-error, AER capability, header logs, TLP prefix logs, ATS, and ARI groups.
- The companion offset/address definitions for these VF10-VF13 registers are outside this chunk, likely in the matching NBIO 2.3 offset header.
- The actual call sites that perform VF configuration, FLR, link control, interrupt programming, AER handling, ATS, ARI, and vendor-specific scratch access are outside this generated mask header.
- Whole-file analysis is needed to confirm whether VF0-VF9 and VF14+ share the same field layout and whether any VF-specific deviations exist outside this line range.
