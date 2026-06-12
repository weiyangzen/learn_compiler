# Chunk Research: chunk_ea7caaebd060_0016

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 36652-39082

## Scope

This chunk is part of AMD NBIO 2.3's generated `*_sh_mask.h` register-field header. It contains C preprocessor constants only: `REGISTER__FIELD__SHIFT` bit positions and `REGISTER__FIELD_MASK` bit masks. There are no functions, structs, runtime branches, storage definitions, or direct MMIO accesses in this line range.

The visible namespace is the PCIe/BIF configuration mask surface for virtual functions under `BIF_CFG_DEV0_EPF0_VF*`. The range starts in the middle of `BIF_CFG_DEV0_EPF0_VF11_LINK_CNTL2`, covers the remainder of VF11's PCIe extended capability fields, contains complete VF12 and VF13 configuration blocks, contains almost all of VF14, and ends at the first shift macro for VF15 `VENDOR_ID`.

## APIs And Register Macro Surface

The practical API exposed by this chunk is a generated macro contract consumed by AMDGPU/NBIO register helpers and any code that needs to compose or extract PCI/PCIe configuration-space fields for SR-IOV-style virtual functions.

VF11 coverage is a tail segment:

- `BIF_CFG_DEV0_EPF0_VF11_LINK_CNTL2` tail masks for target link speed, compliance entry, hardware autonomous speed disable, selectable de-emphasis, transmit margin, modified compliance, compliance SOS, and compliance de-emphasis.
- `BIF_CFG_DEV0_EPF0_VF11_LINK_STATUS2`, MSI, MSI-X, vendor-specific enhanced capability, advanced error reporting, ATS, and ARI register field masks and shifts.

VF12 and VF13 are full repeated blocks for `nbio_nbif0_bif_cfg_dev0_epf0_vf12_bifcfgdecp` and `nbio_nbif0_bif_cfg_dev0_epf0_vf13_bifcfgdecp`:

- Standard PCI configuration identity and header fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `CACHE_LINE`, `LATENCY`, `HEADER`, `BIST`, six BAR-style `BASE_ADDR_*` registers, `CARDBUS_CIS_PTR`, `ADAPTER_ID`, `ROM_BASE_ADDR`, `CAP_PTR`, interrupt line/pin, min grant, and max latency.
- PCIe capability list and base PCIe capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- MSI and MSI-X capability fields: MSI capability pointer and message control, message address low/high, message data, per-vector masks/pending bits, 64-bit message data/mask/pending aliases, MSI-X message control, table location, and PBA location.
- PCIe vendor-specific capability fields: enhanced capability header, VSEC header, and two full-width scratch registers.
- PCIe Advanced Error Reporting fields: enhanced capability header, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, four TLP header log dwords, and four TLP prefix log dwords.
- ATS and ARI extended capability fields: ATS capability/control and ARI enhanced capability/capability/control.

VF14 repeats the same surface from `VENDOR_ID` through `PCIE_ARI_CNTL`, except the chunk boundary ends before any subsequent VF14 continuation or VF15 block beyond `VF15_VENDOR_ID__VENDOR_ID__SHIFT`.

## Control Flow

There is no executable control flow in this chunk. Compile-time consumers select these macros by register and field name, then combine masks and shifts with address definitions from companion NBIO headers to perform reads, writes, read-modify-writes, field extraction, polling, or interrupt/error handling elsewhere.

The field names imply the hardware control paths used by code outside this header:

- Standard PCI config control enables memory access, I/O access, bus mastering, SERR, parity response, fast back-to-back, and interrupt disable bits.
- PCIe device/link programming controls payload size, read request size, relaxed ordering, no-snoop, extended tags, function-level reset initiation, completion timeout, ARI forwarding, atomic operations, ID-based ordering, LTR, OBFF, link retraining, link disable, common clock, link bandwidth interrupts, target link speed, and compliance controls.
- Status paths expose PCI error bits, pending transactions, link training and negotiated speed/width, link equalization phases, downstream component presence, DRS message receipt, and AER correctable/uncorrectable error conditions.
- Interrupt capability paths expose MSI/MSI-X enablement, vector count fields, message addresses/data, table/PBA BAR indicators, mask bits, and pending bits.
- Extended capability paths expose vendor-specific scratch fields, AER logs, ATS enable/STU, and ARI function-group controls.

Actual sequencing, locking, device reset timing, PCI config access rules, and error recovery live in AMDGPU/NBIO implementation code outside this generated mask header.

## State

The chunk defines hardware state layout, not software-owned state. Important state classes include:

- PCI identity and configuration state: vendor/device IDs, revision/class codes, header/BIST fields, BAR and ROM base fields, subsystem IDs, capability pointers, interrupt routing fields, and command/status bits.
- PCIe capability state: maximum payload and link capabilities, FLR capability, link speed/width capability and status, ASPM/power-management fields, role-based error reporting, captured slot power, completion timeout support, LTR/OBFF support, atomic operation support, 10-bit tag support, emergency power reduction, and FRS support.
- PCIe control state: error-reporting enables, payload/request sizing, relaxed ordering, no-snoop, FLR request, completion-timeout disable/value, ARI forwarding, atomic operation request/egress blocking, IDO enablement, LTR enablement, OBFF enablement, link retrain/disable, autonomous speed/width disable, and compliance-mode controls.
- Interrupt state: MSI/MSI-X capability IDs and next pointers, MSI enable/count/64-bit/per-vector masking, message address/data, vector masks and pending bits, MSI-X table size, function mask, MSI-X enable, table BIR/offset, and PBA BIR/offset.
- Error reporting state: AER uncorrectable and correctable status/mask/severity bits for DLP, surprise down, poisoned TLP, flow control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal errors, multicast blocked TLP, atomic egress blocked, TLP prefix blocked, replay rollover/timer, advisory nonfatal, and header-log overflow.
- ATS/ARI state: ATS invalidate queue depth, page-aligned request and global invalidate support, STU, ATC enable, ARI MFVC/ACS function-group capability/enable bits, function group, and next function number.

## Dependencies

This fragment depends directly only on the C preprocessor and the surrounding header context, but the constants are useful only with matching AMD NBIO 2.3 register definitions.

Key external dependencies are:

- The companion NBIO 2.3 register offset/address header that defines the corresponding `BIF_CFG_DEV0_EPF0_VF*` register addresses.
- AMDGPU/NBIO register accessor helpers that expect the generated `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention.
- PCI/PCIe and SR-IOV configuration handling code that maps these virtual-function config blocks to actual hardware functions.
- Hardware register-generation inputs or AMD register specifications for reset values, access types, write-one-to-clear behavior, reserved-bit policy, and VF-specific availability.

The repeated VF12/VF13/VF14 structure indicates a generated per-virtual-function template. Consumers must pair each macro with the same VF instance's register address macro; this header alone does not enforce that pairing.

## Risks

- A wrong shift or mask in this generated data compiles cleanly and can silently program or decode the wrong PCIe config bit.
- The chunk begins mid-register at `VF11_LINK_CNTL2`, so the full field set for that register is split across chunks.
- The chunk ends at `VF15_VENDOR_ID__VENDOR_ID__SHIFT`; the matching `VF15_VENDOR_ID__VENDOR_ID_MASK` and the rest of VF15 are outside this chunk.
- Fields whose hardware names include `MASK` generate identifiers ending in `_MASK_MASK`, for example error-mask registers. String tooling must distinguish the field name from the generated mask suffix.
- Several fields are status, mask, severity, log, enable, or request bits. The macro names do not encode access semantics such as read-only, write-one-to-clear, sticky status, reserved bits, or required polling delays.
- `0x80000000L`, `0xFFF00000L`, and other high-bit `L`-suffixed masks should be used through existing register helpers to avoid signedness-sensitive arithmetic or ad hoc type assumptions.
- The VF blocks are highly repetitive. Manual edits, search/replace, or generated-report merging can easily mix VF12, VF13, VF14, and neighboring VF11/VF15 symbols.

## Unresolved Cross-Chunk References

- Lines before 36652 contain the earlier fields of `BIF_CFG_DEV0_EPF0_VF11_LINK_CNTL2` and prior VF11 register groups.
- Lines after 39082 contain the rest of `BIF_CFG_DEV0_EPF0_VF15_VENDOR_ID` and subsequent VF15 configuration registers.
- Register offsets, reset values, access permissions, and side-effect semantics are not present in this `*_sh_mask.h` fragment and must be resolved from companion generated headers and AMDGPU/NBIO implementation code.
- Runtime users of these macros are not visible here; sequencing and behavior are inferred from field names and standard PCIe/NBIO generated-header conventions.
