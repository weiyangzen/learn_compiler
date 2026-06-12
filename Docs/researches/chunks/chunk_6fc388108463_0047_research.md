# Chunk Research: chunk_6fc388108463_0047

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`  
Line range: 112368-114824

## Scope

This chunk is a generated-style C preprocessor register bitfield header slice for AMD NBIO 7.0 PCI configuration space. It contains no functions, types, storage definitions, or executable control flow. Its public surface is a large set of `#define` macros whose names encode:

- the PCI config address block/function, for example `BIF_CFG_DEV0_EPF7_2`, `BIF_CFG_DEV1_EPF0_2`, and `BIF_CFG_DEV1_EPF1_2`;
- the register name, for example `PCIE_UNCORR_ERR_STATUS`, `DEVICE_CNTL`, `MSIX_TABLE`, or `PCIE_ACS_CAP`;
- the field name;
- either `__SHIFT` or `_MASK`.

Consumers include this header to extract, test, compose, or update fields in memory-mapped or PCI configuration registers by pairing each field's shift and mask constants.

## APIs And Macro Groups

The visible API is entirely macro constants. Every field generally has a `<prefix>__<field>__SHIFT` macro and a matching `<prefix>__<field>_MASK` macro. Masks use `L`-suffixed integer literals and represent the field in its already-shifted register position.

The chunk begins in the middle of the `BIF_CFG_DEV0_EPF7_2` PCIe capability layout. Lines 112368-112755 finish the device 0 endpoint/function 7 advanced PCIe capability definitions:

- `PCIE_ADV_ERR_RPT_ENH_CAP_LIST` fields for enhanced capability `CAP_ID`, `CAP_VER`, and `NEXT_PTR`.
- Advanced error reporting status, mask, and severity fields for uncorrectable errors such as DLP, surprise-down, poisoned TLP, flow control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, multicast blocked TLP, atomic op egress blocked, and TLP prefix blocked.
- Correctable error status and mask fields for receiver error, bad TLP/DLLP, replay rollover, replay timeout, advisory non-fatal error, internal correctable error, and header-log overflow.
- AER capability/control fields such as first error pointer, ECRC generation/check capability and enable bits, multi-header recording, and TLP prefix log presence.
- Header log and TLP prefix log registers, each exposing a full-width 32-bit payload field.
- PCIe BAR enhanced capability list and BAR1 through BAR6 capability/control fields for supported size, BAR index, total BAR count, and selected BAR size.
- Power budgeting enhanced capability, data select, data, and system allocation fields.
- Dynamic Power Allocation (DPA) enhanced capability fields, DPA capability/status/control fields, and substate power allocation slots 0-7.
- Access Control Services (ACS) enhanced capability, capability, and control fields.
- Alternative Routing-ID Interpretation (ARI) enhanced capability, capability, and control fields.

Lines 112756-113954 define the full visible `addressBlock: nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp`, covering `BIF_CFG_DEV1_EPF0_2`. This address block includes:

- Standard PCI configuration identity and command/status fields: vendor/device IDs, command bits, status bits, revision, class codes, cache line, latency, header type, BIST, base address registers, subsystem adapter IDs, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
- Vendor-specific capability and adapter ID write fields.
- Power Management Interface capability/list and status/control fields.
- PCIe base capability registers: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, and `LINK_STATUS`.
- PCIe capability version 2 registers: `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, and reserved slot-capability/control/status2 registers.
- MSI and MSI-X capability registers, including message control, 32-bit and 64-bit address/data forms, mask and pending bits, MSI-X table and pending-bit-array BIR/offset fields.
- SATA capability fields, including BAR location/offset and indexed data port fields.
- PCIe vendor-specific enhanced capability fields and virtual-channel enhanced capability/resource fields for VC0 and VC1.
- PCIe AER, header log, TLP prefix log, BAR enhanced capability, power budgeting, and DPA groups matching the same field layout used by the adjacent endpoint blocks.
- Secondary PCIe extended capability fields, link control 3, lane error status, and lane 0-15 equalization control fields.
- ACS, LTR, and ARI enhanced capability blocks.

Lines 113955-114824 start the next visible `addressBlock: nbio_nbif0_bif_cfg_dev1_epf1_bifcfgdecp`, covering the first part of `BIF_CFG_DEV1_EPF1_2`. This block repeats the same broad shape as endpoint/function 0:

- Standard PCI identity, command/status, class, BAR, ROM, capability pointer, interrupt, and latency fields.
- Vendor, subsystem, PMI, and some USB/SATA-adjacent fields such as `SBRN`, `FLADJ`, and `DBESL_DBESLD`.
- PCIe capability, device, and link fields through PCIe v2 link/slot status.
- MSI, MSI-X, SATA, vendor-specific, AER, header log, TLP prefix log, BAR enhanced capability, power budgeting, and DPA fields.
- The chunk ends after the `BIF_CFG_DEV1_EPF1_2_PCIE_ACS_CAP` shift definitions and before that register's mask definitions.

## Control Flow

There is no runtime control flow in this chunk. The only "flow" is declarative ordering:

1. Register comments identify the logical register.
2. One or more `__SHIFT` macros define field bit positions.
3. Matching `_MASK` macros define the in-register bit mask for each field.
4. Address block comments separate PCI configuration spaces for different device/function instances.

Downstream code controls behavior by reading a register value, applying the relevant mask and shift, and sometimes writing a modified value back through register access helpers defined outside this file.

## State

The header itself owns no mutable state. It describes hardware state exposed through PCIe/NBIO configuration registers. The state categories visible in this chunk include:

- PCI config identity and enumeration state: vendor IDs, device IDs, class codes, BARs, ROM BAR, capability pointers, and interrupt routing.
- PCI command and status state: memory/I/O enables, bus mastering, parity/error status, capability list presence, and transaction state.
- Power management state: PME enable/status, power state, DPA substate status/control, power budgeting values, and system allocation.
- PCIe link state: link speed/width, training status, equalization status, lane error status, lane equalization presets, ASPM/clock power management, and link bandwidth notification bits.
- Error reporting state: AER uncorrectable/correctable status, masks, severities, header logs, TLP prefix logs, and ECRC controls.
- Interrupt state: MSI/MSI-X enable/control, message address/data, vector masking, pending bits, table offsets, and PBA offsets.
- Isolation/routing state: ACS capability/control bits, LTR latency values, ARI capability/control bits, and virtual-channel controls.

## Dependencies

This chunk depends on the broader generated register-header convention used by AMDGPU ASIC register headers:

- Symbol names must align with address/register definitions in companion offset/header files, likely the corresponding `nbio_7_0_offset.h` or related generated NBIO register definition headers.
- Callers are expected to know register widths and access methods from surrounding AMDGPU/NBIO code; this file provides field masks and shifts only.
- The bit assignments mirror PCI/PCIe capability layouts and AMD-specific NBIO endpoint/function register maps.
- Correct use normally relies on helper macros or idioms outside this chunk, such as extracting `(value & FIELD_MASK) >> FIELD_SHIFT` or composing `(field << FIELD_SHIFT) & FIELD_MASK`.

There are no direct `#include` directives, type references, function calls, or local macro dependencies in this slice.

## Risks And Notes

- Because this is generated-style data, small numeric mistakes in a shift or mask silently corrupt hardware interpretation. The main validation risk is consistency with the ASIC register database and companion offset definitions, not local C logic.
- Repeated register groups across `DEV0_EPF7`, `DEV1_EPF0`, and `DEV1_EPF1` make copy/paste or generation drift hard to spot during review. The same semantic fields often recur under different endpoint/function prefixes.
- The file exposes masks as already-positioned values. Callers must not shift masks again, and field values must be masked after shifting when composing writes.
- Some registers are reserved or full-width payload fields. Consumers should preserve reserved bits on writes unless hardware documentation explicitly allows writing them.
- AER status bits may be write-one-to-clear or otherwise side-effectful at the hardware access layer. This header does not encode access semantics, so write behavior must be verified in the register documentation or caller code.
- The chunk starts and ends at register boundaries only partially: it begins just after the `PCIE_ADV_ERR_RPT_ENH_CAP_LIST` comment from the previous chunk and ends before the `BIF_CFG_DEV1_EPF1_2_PCIE_ACS_CAP` mask macros. Any merged report should avoid treating either partial group as complete based on this chunk alone.

## Unresolved Cross-Chunk References

- The comment for `BIF_CFG_DEV0_EPF7_2_PCIE_ADV_ERR_RPT_ENH_CAP_LIST` is at line 112367, immediately before this chunk. This chunk contains the field macros but not the opening comment line.
- The preceding `BIF_CFG_DEV0_EPF7_2` standard PCIe, vendor-specific, MSI/MSI-X, SATA, VC, or earlier capability fields are outside this chunk and must be obtained from earlier chunks to describe the complete endpoint/function 7 block.
- The `BIF_CFG_DEV1_EPF1_2_PCIE_ACS_CAP` register is incomplete in this chunk: lines 114817-114824 provide only shift macros, while masks start at line 114825 in the next chunk.
- The remainder of the `BIF_CFG_DEV1_EPF1_2` endpoint/function 1 block, including ACS control and any later LTR/ARI or additional capability registers, continues after this chunk.
- Actual register offsets, address constants, access functions, and any higher-level AMDGPU code paths that consume these macros are outside this header slice.
