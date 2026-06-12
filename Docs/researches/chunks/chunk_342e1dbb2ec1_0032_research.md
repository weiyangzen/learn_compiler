# Chunk Research: chunk_342e1dbb2ec1_0032

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`  
Line range: 76047-78469

## Scope And Role

This chunk is a generated AMDGPU NBIO 2.3 register field shift/mask header section. It defines C preprocessor constants for PCIe configuration-space bitfields for NBIF0 device 0, endpoint function 0 virtual functions. It contains no functions, structs, enums, or executable statements.

The visible API is a macro namespace for `BIF_CFG_DEV0_EPF0_VF*_0_*` registers. Each register field is exposed as a `__SHIFT` macro and a matching `_MASK` macro. The requested range contains 2,142 `#define` lines: 1,071 shift definitions and 1,071 mask definitions.

Coverage by VF instance:

- `VF26_0`: tail of the VF26 configuration block, from `BASE_ADDR_5` through `PCIE_ARI_CNTL`.
- `VF27_0`: complete visible block, from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `VF28_0`: complete visible block, from `VENDOR_ID` through `PCIE_ARI_CNTL`.
- `VF29_0`: beginning/middle of the VF29 block, from `VENDOR_ID` through `MSIX_CAP_LIST`, ending before `MSIX_MSG_CNTL`.

## APIs And Visible Entry Points

The exported names follow the generated AMD register convention:

- `BIF_CFG_DEV0_EPF0_VF<n>_0_<REGISTER>__<FIELD>__SHIFT`: bit position for a field within the named PCI configuration register.
- `BIF_CFG_DEV0_EPF0_VF<n>_0_<REGISTER>__<FIELD>_MASK`: mask for extracting or preserving the field.
- Comment markers such as `//BIF_CFG_DEV0_EPF0_VF27_0_DEVICE_CNTL` and `// addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_vf28_bifcfgdecp` group the generated definitions.

Major visible register families:

- Basic PCI configuration header fields: vendor/device ID, command, status, revision/class/interface, cache-line/latency/header/BIST, BARs 1-6, CardBus CIS pointer, subsystem adapter ID, ROM base, capability pointer, interrupt line/pin, min grant, and max latency.
- PCIe capability registers: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- MSI/MSI-X capability registers: MSI capability list/control, message address low/high, message data, mask, pending bits, 64-bit variants, and MSI-X capability list. Complete MSI-X message-control/table/PBA definitions are present for VF26-VF28 but are outside the visible VF29 tail.
- PCIe vendor-specific extended capability registers: enhanced capability list, vendor-specific header, and two scratch registers for VF26-VF28.
- Advanced Error Reporting registers: AER enhanced capability list; uncorrectable error status/mask/severity; correctable error status/mask; advanced error capability/control; header logs 0-3; and TLP prefix logs 0-3 for VF26-VF28.
- ATS and ARI extended capability registers: ATS capability/control and ARI capability/control for VF26-VF28.

## Control Flow

There is no runtime control flow in this chunk. The file is declarative compile-time metadata.

The structural flow is sequential and repetitive:

1. Finish VF26 after earlier chunk content already defined the first part of that virtual function's PCI config block.
2. Define complete VF27 PCI config, PCIe capability, MSI/MSI-X, vendor-specific, AER, ATS, and ARI field masks/shifts.
3. Repeat the same shape for VF28.
4. Begin VF29 and define its PCI config header, PCIe capability, and MSI fields through `MSIX_CAP_LIST`, then stop at the line-range boundary.

Downstream code is expected to combine these field macros with companion register address/offset macros and register access helpers. Typical consumers read a register value, clear a field with `_MASK`, shift a new field value by `__SHIFT`, then write the updated register value, or read and decode status bits by masking and shifting.

## State And Data

All state represented here is hardware state encoded in NBIO PCIe configuration-space bitfields for SR-IOV-style virtual functions.

Important state categories:

- PCI command/status state: I/O and memory-space enablement, bus master enablement, special-cycle/memory-write-invalidate/VGA-palette/snoop/parity/SERR/interrupt-disable controls, plus interrupt, capability-list, master-abort, target-abort, system-error, and parity status bits.
- Identity and address state: vendor/device IDs, revision/class/prog-if bytes, BAR base-address fields, subsystem vendor/device IDs, ROM base, CardBus CIS pointer, and capability-list pointers.
- PCIe device/link state: supported payload size, phantom/extended tags, acceptable latencies, role-based error reporting, slot power limits, FLR capability, error-report enable bits, max read request size, FLR initiation, current and supported link speeds/widths, link training, data-link active, bandwidth management, DRS signaling, equalization status, crosslink/presence detection, and de-emphasis state.
- PCIe capability 2 state: completion-timeout capabilities/control, ARI forwarding, atomic operation support/control, ID-based ordering, LTR enablement, emergency power reduction, 10-bit tag support/control, OBFF, TLP prefix support/blocking, and FRS support.
- Interrupt state: MSI enable/multiple-message/64-bit/per-vector mask capability, MSI message address/data, MSI mask and pending bit arrays, and MSI-X capability list/control/table/PBA fields for the complete VF26-VF28 sections.
- Error-reporting state: uncorrectable and correctable PCIe AER status/mask/severity fields, first-error pointer, ECRC generation/check capability and enablement, multiple-header recording, TLP prefix log presence, header log words, and TLP prefix log words.
- ATS/ARI state: ATS invalidate queue depth, page-aligned request support, STU, ATS enablement; ARI MFVC/function-groups/next-function-number capabilities and MFVC/ACS/function-group controls.

## Dependencies

This chunk depends on the broader generated AMDGPU ASIC register include ecosystem:

- Companion NBIO 2.3 offset/address headers provide the register addresses. This `_sh_mask.h` slice only provides field positions and masks.
- Adjacent chunks of `nbio_2_3_sh_mask.h` provide the missing beginning of VF26 and the continuation of VF29.
- Register access helpers elsewhere in AMDGPU combine address macros with these shift/mask macros for MMIO or PCI configuration-space read/modify/write operations.
- Token-pasting callers may depend on exact generated spelling, including `BIF_CFG_DEV0_EPF0`, `VF<n>_0`, register names, field names, `__SHIFT`, and `_MASK` suffixes.
- The repeated VF blocks implicitly depend on the SR-IOV virtual-function numbering and the corresponding hardware address blocks, shown by `addressBlock` comments for VF27, VF28, and VF29.

## Risks And Edge Cases

- The range starts at `VF26_0_BASE_ADDR_5`; the earlier VF26 definitions for vendor/device ID, command/status, revision/class, BARs 1-4, and BIST are outside this chunk. A chunk-local parser would see VF26 as incomplete by design.
- The range ends at `VF29_0_MSIX_CAP_LIST`; the VF29 `MSIX_MSG_CNTL`, MSI-X table/PBA, vendor-specific, AER, ATS, and ARI definitions continue after this chunk.
- The repeated VF27/VF28 blocks have highly similar names and identical-looking fields. Copying a macro from the wrong VF instance can compile while targeting the wrong virtual function.
- Some registers are capability/status words where writes may have side effects in hardware, especially status bits, AER status, FLR initiation, link control, MSI/MSI-X controls, and ATS/ARI controls. These macros do not encode write semantics.
- Reserved fields such as `DEVICE_STATUS2__RESERVED` are exposed with masks. Consumers should preserve reserved bits unless the hardware programming guide requires a specific write value.
- Multi-bit fields require masking and shifting as a pair. Using a `_MASK` without applying the matching `__SHIFT`, or assuming masks are already shifted field values, will decode or program wrong values.
- All constants use generated long integer literals such as `0xFFFFFFFFL`, `0x80000000L`, and 16-bit-looking masks with an `L` suffix. Code should avoid narrowing signed intermediates when combining full-width masks.
- AER field groups repeat across status, mask, and severity registers with the same bit positions but different meanings. Cross-using status/mask/severity macros can produce plausible but wrong code.

## Unresolved Cross-Chunk References

- The beginning of the VF26 address block is immediately before line 76047 and is needed for a complete VF26 register list.
- The remainder of the VF29 address block starts after line 78469, beginning with `BIF_CFG_DEV0_EPF0_VF29_0_MSIX_MSG_CNTL` and continuing through vendor-specific, AER, ATS, and ARI groups.
- Earlier chunks likely define VF0-VF25 blocks with the same generated shape; they are needed to confirm whether every VF instance has identical PCIe capability layout.
- Later chunks likely continue VF29 and subsequent VF instances, if present; those are needed to understand the full virtual-function count covered by this header.
- Register address definitions, base indices, and actual AMDGPU programming sequences are outside this shift/mask header and must be resolved from companion NBIO generated headers and driver source.
