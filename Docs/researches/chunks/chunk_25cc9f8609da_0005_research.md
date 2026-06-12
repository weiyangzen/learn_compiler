# Chunk Research: chunk_25cc9f8609da_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`
Line range: 9856-12259

## Scope

This chunk is a generated AMD NBIF 6.3.1 register shift/mask header segment. It contains 2,156 preprocessor `#define` entries and address-block comments, with no functions, types, executable statements, or include directives. The chunk begins in the tail of `RCC_DEV0_0_RCC_BACO_CNTL_MISC` masks, then covers several register groups:

- `RCC_DEV0_0_*` root/route/config control registers for VDM, PCIe margining, GPU IOV, console IOV, peer ranges, bus controls, host bus number capture, peer framebuffer offsets, requester ID restore, LTR, and multi-host arbitration.
- `nbif_rcc_dev0_epf0_BIFDEC2` MSI-X vector table style macros for EPF0 graphics MSI-X vectors and PBA.
- `nbif_rcc_strap_BIFDEC1` strap fields for global RCC straps, port straps, and EPF0/EPF1 function straps.
- `nbif_bif_bx_pf_BIFPFVFDEC1` PF0 fields for BME status, atomic error logging, doorbell self-ring GPA aperture, HDP coherency flush controls, GPU HDP flush request/done bits, transaction pending status, and PF mailbox buffers/control/interrupts.
- `nbif_rcc_dev0_epf0_BIFPFVFDEC1` EPF0 PF/VF decode fields for RCC error logging, doorbell aperture enable, config memory size, reserved config, and IOV function identification.
- `nbif_gdc_GDCDEC` and `nbif_gdc_s2a_GDCS2A_DEC` GDC arbitration, clock/power gating, ATDMA, S2A doorbell entry controls, common doorbell control, and NBIF graphics doorbell status.
- Start of `nbif_bif_cfg_dev0_epf2_bifcfgdecp`, defining PCI config-space field masks for EPF2 from vendor/device IDs through PCIe capabilities, MSI/MSI-X, vendor-specific capability headers, and part of AER uncorrectable error status/mask.

## APIs

The API surface is entirely macro-based. Each register field is exposed as:

- `REGISTER__FIELD__SHIFT`, giving the bit offset.
- `REGISTER__FIELD_MASK`, giving the raw bitmask with an `L` integer suffix.

Consumers combine these with register addresses from companion `*_d.h` headers and AMDGPU register helpers. The common usage pattern is to extract a field with `(value & FIELD_MASK) >> FIELD__SHIFT`, or build a register value by shifting and masking a field value. This header itself does not provide read/write helpers or encode/decode functions.

The visible macro namespaces imply hardware-facing APIs for:

- PCIe root/control behavior: payload/read request size overrides, root error logging, completion handling, requester IDs, bus numbers, peer routing ranges, and link controls.
- PCIe and platform capabilities: VDM support, margining capabilities, LTR, MSI/MSI-X, PCIe device/link capabilities, AER status and masking.
- Virtualization and IOV: GPU HostVM enable, console IOV mode, VF offset/stride, GPUIOV region fields, IOV function IDs, mailbox fields, and doorbell aperture controls.
- Doorbell and coherency flows: HDP coherency flush request/done bits, S2A doorbell entry controls, graphics doorbell status, and PF self-ring GPA aperture.
- Strap-derived configuration: device, port, function, BAR, link, capability, and feature defaults sampled from strap registers.

## Control Flow

There is no runtime control flow in this chunk. The effective flow is compile-time substitution:

1. A consuming C source includes this generated mask header.
2. The compiler expands the requested field macros into integer constants.
3. Runtime control flow lives in the caller that reads or writes the corresponding MMIO/config register.

The order inside the file is still meaningful for research because it follows address-block/register ordering. This chunk crosses address-block boundaries at lines 10140, 10200, 10958, 11198, 11220, 11311, and 11630. The beginning and end are partial register groups: line 9856 starts after the `RCC_BACO_CNTL_MISC` field shifts, and line 12259 cuts off before the complete `BIF_CFG_DEV0_EPF2_PCIE_UNCORR_ERR_MASK` field set is finished.

## State

The state represented here is hardware register state, not C memory state. Important state surfaces include:

- Root/config state: `RCC_DEV0_0_RCC_RESET_EN`, `RCC_DEV0_0_RCC_VDM_SUPPORT`, margining parameter controls, GPUIOV/HostVM/console IOV controls, peer register ranges, bus controls, config aperture sizing, XDMA bounds, bus number lists, peer framebuffer offsets, dev/function lists, link controls, requester ID restore, LTR, and MH arbitration.
- MSI-X state: EPF0 graphics MSI-X vector address/data/control fields and PBA bits.
- Strap state: `RCC_STRAP0_*` fields carry sampled hardware defaults for BIF/RCC features, port/link behavior, advertised PCIe capabilities, BAR sizing, MSI/MSI-X properties, ACS/ATS/PASID/PRI-like feature exposure, and EPF0/EPF1 function defaults.
- PF/VF and mailbox state: PF0 BME status, atomic error log fields, doorbell GPA aperture bounds/enables, HDP coherency request/done state, transaction pending indication, mailbox transmit/receive DWORDs, mailbox control bits, mailbox interrupt control, and VMHV mailbox bits.
- GDC/S2A state: GDC queue arbitration, clock/power gating controls, page-gating master/slave controls, ATDMA controls, S2A doorbell target/source/enables for entries 0 through 15, common doorbell controls, and NBIF graphics doorbell status.
- EPF2 PCI config state: standard PCI command/status/header/BAR/ROM/capability fields, PM capability/status, PCIe capability/device/link controls, PCIe 2.0+ capability/control/status, MSI and MSI-X capability state, vendor-specific capability headers/scratch registers, and AER uncorrectable error status/mask bits through `UNCORR_INT_ERR_MASK_MASK` at the chunk end.

## Dependencies

- This file depends on consumers knowing the matching register address definitions, usually from the sibling NBIF ASIC register definition header. The masks alone do not identify MMIO offsets.
- The macro naming convention is generated and must remain synchronized with AMD hardware XML/register databases and with companion headers for the same ASIC/IP revision.
- AMDGPU code that manipulates PCIe, SR-IOV/IOV, doorbells, mailbox, HDP flush, GDC, and capability advertisement likely depends on these exact names and bit positions.
- PCI/PCIe semantics are external dependencies for many fields: command/status bits, MSI/MSI-X capability layout, link/device capability/control/status, LTR, AER, and vendor-specific enhanced capability layout.
- Virtualization paths depend on the PF/VF mailbox, function ID, doorbell aperture, GPUIOV, HostVM, console IOV, and strap fields being interpreted consistently across driver, firmware, and hardware.

## Risks

- Boundary risk: the first two lines are only `RCC_BACO_CNTL_MISC` masks; their matching shifts are in the previous chunk. The final register group, `BIF_CFG_DEV0_EPF2_PCIE_UNCORR_ERR_MASK`, is incomplete in this chunk and continues later.
- Width/sign risk: masks use an `L` suffix, including 32-bit-high masks such as `0xE0000000L`, `0xFFFFFFFFL`, and `0x80000000L`. On platforms where `long` width differs, consumers should use the kernel's existing unsigned register helper conventions rather than relying on signed arithmetic.
- Bitfield pairing risk: many fields appear as shift/mask pairs with mechanically related names. A typo or generated mismatch between a shift and mask would silently corrupt register programming. No validation exists in this header.
- Hardware behavior risk: macros for reset, bus-master status, requester ID restore, HDP coherency flush, mailbox interrupts, doorbell apertures, and AER masks affect ordering, visibility, interrupt routing, and error reporting. Incorrect caller-side use can create hangs, missed interrupts, stale memory visibility, or hidden PCIe errors.
- Strap interpretation risk: strap fields look like static defaults, but consumers may treat them as policy inputs for advertised capabilities or feature enables. Misinterpreting a strap bit can expose unsupported PCIe/IOV features or suppress required ones.
- Repetition risk: S2A doorbell entries 0 through 15 are mostly repeated layouts. Caller loops or generated tables must keep entry indexes aligned with the right macro names and hardware doorbell slots.

## Unresolved Cross-Chunk References

- The enclosing `RCC_DEV0_0_RCC_BACO_CNTL_MISC` register starts before line 9856; its shifts and comment header are outside this chunk.
- The complete `BIF_CFG_DEV0_EPF2_PCIE_UNCORR_ERR_MASK` definition continues after line 12259, so later fields such as remaining uncorrectable-mask bits are not visible here.
- Register addresses, reset values, access permissions, and any read/write side effects are not in this `*_sh_mask.h` chunk. They must be resolved from companion generated register headers or hardware documentation.
- The EPF2 PCI config-space block begins here but likely continues into later chunks for correctable error, AER control, and further enhanced capability fields.
- Actual call sites that use these macros are outside this file. Driver behavior around HDP flushes, mailbox protocol, IOV setup, doorbell routing, and PCIe capability programming requires cross-reference against AMDGPU source files that include this header.
