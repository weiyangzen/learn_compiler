# Chunk Research: chunk_bbb7b99b1ac8_0021

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_0_sh_mask.h`
Line range: 48936-51580

## Scope

This chunk is generated-style register field metadata for AMD NBIO 7.0. It contains C preprocessor `#define` constants only: each register field is represented by a `__SHIFT` value and a matching `_MASK` value. There are no functions, structs, inline helpers, enums, or executable statements in this slice.

The line range starts inside the `BIF_CFG_DEV1_EPF1_1_SATA_CAP_1` register field list, continues through the tail of the `BIF_CFG_DEV1_EPF1_1` PCIe extended capability definitions, covers the full `nbio_nbif0_bif_cfg_dev1_epf2_bifcfgdecp` field-mask block, and then covers MSI-X table decode masks for AMDGFX, PSP, USB3_0, and the first part of USB3_1.

## APIs And Definitions

The public API surface of this chunk is a large set of preprocessor symbols consumed by AMDGPU/NBIO register access code elsewhere. The naming pattern is:

`<REGISTER>__<FIELD>__SHIFT` for the bit offset, and `<REGISTER>__<FIELD>_MASK` for the bit mask.

Major definition groups:

- `BIF_CFG_DEV1_EPF1_1_*`: tail end of endpoint function 1 configuration-space metadata, including SATA IDP index/data, PCIe vendor-specific extended capability, AER status/mask/severity, AER header/TLP prefix logs, resizable BAR capability/control registers for BAR1-BAR6, power budgeting, Dynamic Power Allocation, ACS, and ARI.
- `BIF_CFG_DEV1_EPF2_1_*`: endpoint function 2 PCI configuration-space metadata beginning at the `nbio_nbif0_bif_cfg_dev1_epf2_bifcfgdecp` address block. It includes standard PCI header fields, BARs, subsystem IDs, capability list pointers, power management, USB-related SBRN/FLADJ/DBESL fields, PCIe capability/status/control/link fields, MSI/MSI-X capability fields, SATA capability fields, AER, resizable BAR, power budget, DPA, ACS, and ARI.
- `PCIEMSIX_AMDGFX_PCIEMSIX_VECT0..31_*`: AMDGFX MSI-X table decoder fields. Each vector has address-low, address-high, message-data, and control definitions.
- `PCIEMSIX_PSP_PCIEMSIX_VECT0..31_*`: PSP MSI-X table decoder fields, following the same vector layout.
- `PCIEMSIX_USB3_0_PCIEMSIX_VECT0..31_*`: USB3_0 MSI-X table decoder fields, following the same vector layout.
- `PCIEMSIX_USB3_1_PCIEMSIX_VECT0..11_*`: first part of the USB3_1 MSI-X table decoder fields visible in this chunk.

Common field shapes:

- Capability-list registers use `CAP_ID`, `CAP_VER` or `NEXT_PTR` fields.
- AER uncorrectable/correctable registers expose status, mask, severity, and logging fields for PCIe error handling.
- MSI/MSI-X fields expose message control, message address/data, table/PBA BAR indicators, and table offsets.
- MSI-X table entries expose `MSG_ADDR_LO` at shift 2 with mask `0xFFFFFFFCL`, full-width `MSG_ADDR_HI` and `MSG_DATA`, and a one-bit `MASK_BIT`.

## Control Flow

There is no runtime control flow in this chunk. Include-time behavior is simple textual macro expansion by the C preprocessor. Runtime behavior depends entirely on call sites that include this header and use these masks with register read/modify/write helpers.

The apparent ordering still matters as register-map documentation:

- The first block continues the EPF1 capability chain.
- The EPF2 block is a sequential PCI config-space field map.
- The MSI-X table decoder blocks are repeated fixed-layout vector tables for separate clients.

## State

This file does not allocate or mutate software state. The constants describe hardware-visible register fields. When used by driver code, the fields correspond to hardware state such as:

- PCI command/status bits and class/header/BAR fields.
- Power management state, PME enable/status, and data-scale/data-select fields.
- PCIe link capability, negotiated link status, link control, link capability 2/control 2/status 2.
- MSI and MSI-X enable, mask, pending, table, PBA, address, and data fields.
- PCIe AER status/mask/severity bits and captured header/TLP prefix logs.
- ACS/ARI/DPA/resizable BAR capability and control state.

The MSI-X table decoder state is per vector. Each vector's message address, message data, and mask bit are independent, while full interpretation depends on matching address definitions from nearby address headers or earlier/later chunks.

## Dependencies

Direct dependencies are minimal because this chunk is macro-only. Practical dependencies are external:

- C translation units must include this header, directly or through AMDGPU/NBIO register headers.
- Register access helpers elsewhere must combine these masks with matching register offsets, which are not defined in this `_sh_mask.h` chunk.
- Matching address/register-index definitions are likely in companion generated headers such as `nbio_7_0_offset.h` or adjacent sections of this same source file.
- The hardware contract is AMD NBIO 7.0 PCIe/NBIO register layout. These masks are meaningful only for ASICs matching that register map.

## Risks

- The chunk begins mid-register at line 48936. `BIF_CFG_DEV1_EPF1_1_SATA_CAP_1__SATA_CAP_BAR_LOC__SHIFT` and `__SATA_CAP_BAR_OFFSET__SHIFT` are immediately before the requested range, so a consumer looking only at this chunk sees an incomplete `SATA_CAP_1` definition.
- The chunk ends mid-USB3_1 MSI-X table after `PCIEMSIX_USB3_1_PCIEMSIX_VECT11_CONTROL`. Vectors 12-31 are outside this chunk, so any per-table completeness check must continue into the next chunk.
- Generated macro names are long and mechanically repetitive. A typo in a consumer can silently select a wrong endpoint/function/client if a similarly named macro exists.
- Some masks are narrower than 32 bits and use different literal widths (`0xFFL`, `0x00FFL`, `0xFFFFFFFFL`). Consumers should use unsigned register-width types to avoid sign/width surprises in expressions.
- AER, ACS, ARI, power, and MSI-X masks affect security/isolation, interrupt delivery, and error reporting when used in writes. Incorrect read/modify/write masks could enable peer-to-peer behavior, mask interrupts, or hide PCIe errors.
- This header does not encode access permissions, reset values, side effects, or write-one-to-clear semantics. Call sites must get those semantics from hardware documentation or higher-level driver policy.

## Unresolved Cross-Chunk References

- Previous chunk: the beginning of `BIF_CFG_DEV1_EPF1_1_SATA_CAP_1` is outside this range. The full SATA capability context and earlier EPF1 config-space fields must be resolved there.
- Previous chunk: EPF1 capability-list ordering before `SATA_CAP_1` is not visible here, so the complete PCI capability chain for EPF1 requires earlier lines.
- Next chunk: `PCIEMSIX_USB3_1_PCIEMSIX_VECT12` through `VECT31` are expected to continue after line 51580.
- Later companion blocks: MSI-X pending-bit or PBA decoder address blocks for AMDGFX/PSP/USB3 clients appear outside this range and are needed to understand complete MSI-X behavior.
- Offset definitions: this chunk provides masks/shifts but not register addresses. Any merged research should connect these symbols to the corresponding offset/header definitions.
