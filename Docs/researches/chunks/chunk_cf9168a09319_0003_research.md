# Chunk Research: chunk_cf9168a09319_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`
Line range: 4905-7326

## Scope

This chunk is a generated-style C preprocessor register field header for AMD NBIF 6.3.1 PCIe/BIF configuration space. It contains only `#define` constants and address-block comments. There are no functions, structs, enums, conditionals, includes, or executable statements in this range.

The range starts inside `BIF_CFG_DEV0_EPF0_VF4_PCIE_CAP`, covers the remainder of VF4's PCIe capability and most of its advanced capability field masks, then emits full config-space mask/shift blocks for `BIF_CFG_DEV0_EPF0_VF5` and `BIF_CFG_DEV0_EPF0_VF6`, and finally emits the beginning through MSI/MSI-X control fields for `BIF_CFG_DEV0_EPF0_VF7`. It stops inside `BIF_CFG_DEV0_EPF0_VF7_MSIX_MSG_CNTL`.

## APIs And Exports

The exported API surface is a large set of preprocessor macros. Each visible register field is represented by one or both of:

- `<REGISTER>__<FIELD>__SHIFT`, the field's low-bit position.
- `<REGISTER>__<FIELD>_MASK`, the field's bit mask.

Major macro families visible in this chunk:

- VF4 PCIe capability tail: `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- VF4 MSI/MSI-X and enhanced capabilities: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, MSI message address/data/mask/pending registers, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, `MSIX_PBA`, vendor-specific enhanced capability list/header/scratch registers, PCIe AER enhanced capability list, uncorrectable/correctable error status/mask/severity fields, AER capability/control, header log and TLP prefix log registers, and ARI enhanced capability/cap/control fields.
- VF5 and VF6 complete virtual-function config-space field groups for vendor/device IDs, command/status, revision/class code, cache-line/latency/header/BIST, BARs 1-6, CardBus CIS pointer, subsystem adapter IDs, ROM base, capability pointer, interrupt/min/max latency bytes, PCIe capability, device/link capability/control/status, second-generation PCIe capability/control/status, MSI, MSI-X, vendor-specific enhanced capability, AER, and ARI fields.
- VF7 config-space field groups from vendor/device IDs through PCIe capability, device/link capability/control/status, second-generation PCIe capability/control/status, MSI registers, `MSIX_CAP_LIST`, and the first four macros of `MSIX_MSG_CNTL`.

Because this header only defines macros, consumers access it by inclusion. There is no linker-visible C symbol or callable API.

## Control Flow

There is no runtime control flow in this chunk. The ordering is declarative and mirrors PCI configuration-space layout for repeated SR-IOV virtual functions:

1. Finish the `VF4_PCIE_CAP` field pair that began before this chunk.
2. Define VF4 PCIe capability, MSI/MSI-X, vendor-specific, AER, and ARI field masks/shifts.
3. Start `addressBlock: nbif_bif_cfg_dev0_epf0_vf5_bifcfgdecp` and emit the VF5 config-space register field layout.
4. Start `addressBlock: nbif_bif_cfg_dev0_epf0_vf6_bifcfgdecp` and emit the VF6 config-space register field layout.
5. Start `addressBlock: nbif_bif_cfg_dev0_epf0_vf7_bifcfgdecp` and emit the VF7 layout through the partial MSI-X message-control register.

Runtime code elsewhere will combine `_MASK` and `__SHIFT` macros to pack, unpack, preserve, or test PCIe config/MMIO register values. This chunk does not show reads, writes, polling, locking, sequencing, or error handling.

## State And Data Model

The represented state is hardware register bit layout for NBIF PCIe configuration registers, not software-owned mutable state.

- The repeated prefixes `BIF_CFG_DEV0_EPF0_VF4`, `VF5`, `VF6`, and `VF7` encode virtual-function-specific PCI config register views under device 0 / endpoint function 0.
- Standard PCI config registers include ID, command/status, class/revision, BARs, ROM base, interrupt line/pin, and capability pointers. Most simple data fields are full-width or byte/word fields with shift zero.
- PCIe capability fields model advertised and controlled device/link behavior: payload size, phantom functions, extended tags, error reporting enables, FLR, link speed/width, ASPM/PM controls, retrain/link-disable bits, completion timeout, ARI forwarding, atomic operations, ID-based ordering, LTR, OBFF, emergency power reduction, DRS, and link equalization/status bits.
- MSI/MSI-X fields model interrupt capability list entries, enable bits, multi-message capability/enables, 64-bit MSI address/data fields, per-vector masking/pending state, MSI-X table size/function mask/enable, and table/PBA BAR indicator plus offset fields.
- AER fields model uncorrectable and correctable error status, masks, and severity classification. Visible uncorrectable fields include DLP, surprise down, poisoned TLP, flow control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, MC blocked TLP, atomic-op egress blocked, TLP prefix blocked, and poisoned TLP egress blocked. Correctable fields include receiver error, bad TLP/DLLP, replay rollover/timer timeout, advisory nonfatal, correctable internal error, and header log overflow.
- Full-width log and scratch registers use masks such as `0xFFFFFFFFL` with shift zero; parsers should treat these as intentional data fields rather than missing subfield detail.
- Some field names naturally end in `MASK`, producing macros with names like `...__DLP_ERR_MASK_MASK`. This is part of the generated naming scheme for a register field named `DLP_ERR_MASK`, not a duplicate suffix bug by itself.

The chunk mutates no state. Hardware state changes only when downstream driver code writes the corresponding registers using these masks.

## Dependencies

This chunk depends on surrounding file context for:

- The file-level include guard and any license/generated-file metadata outside the requested range.
- Register address definitions in companion NBIF generated headers. This file supplies field masks and shifts only, not the register offsets or access paths.
- Consistent generated naming across adjacent chunks for `VF0`-`VF7` and possibly later virtual-function blocks.
- AMDGPU/NBIF and PCIe/SR-IOV driver code that includes this header and uses the exact macro names while accessing config-space or MMIO registers.
- The hardware register specification or generator inputs that establish the authoritative field positions and masks. No generator source or reset/default-value metadata is visible here.

There are no local type, function, include, or library dependencies inside the chunk.

## Risks And Invariants

- Boundary integrity matters. Line 4905 is the final `__SHIFT` macro for `BIF_CFG_DEV0_EPF0_VF4_PCIE_CAP`; the preceding `VERSION`, `DEVICE_TYPE`, and `SLOT_IMPLEMENTED` shift macros are before this chunk. Line 7326 is only `BIF_CFG_DEV0_EPF0_VF7_MSIX_MSG_CNTL__MSIX_TABLE_SIZE_MASK`; the matching `MSIX_FUNC_MASK_MASK` and `MSIX_EN_MASK` macros follow outside this chunk.
- Each field's mask and shift must remain synchronized. A typo can compile cleanly while corrupting PCI config register packing/unpacking.
- VF5 and VF6 are full repeated layouts and should stay structurally aligned with each other and with adjacent VF blocks unless hardware intentionally differs. VF4 and VF7 look incomplete here because of chunk boundaries, not necessarily because the source layout is incomplete.
- AER and status fields may have write-one-to-clear or hardware-updated behavior in consumers. This header does not encode access semantics, so callers must rely on PCIe/NBIF code and hardware docs before writing status bits.
- Reserved or absent bit positions are implicit gaps in the masks. Writers should preserve unknown bits during read-modify-write operations unless the broader driver has explicit reset/programming rules.
- Macros with repeated `MASK` tokens are vulnerable to naive name parsers that strip only one suffix and misidentify the logical field name.
- Manual edits to generated register headers are high risk: misaligned VF register definitions can break SR-IOV virtual-function enumeration, FLR, link management, interrupt delivery, or PCIe error reporting at runtime without causing compile failures.

## Unresolved Cross-Chunk References

- The start of `BIF_CFG_DEV0_EPF0_VF4_PCIE_CAP` is in the previous chunk, including several shift macros and likely the capability-list block immediately before it.
- The rest of `BIF_CFG_DEV0_EPF0_VF7_MSIX_MSG_CNTL`, `MSIX_TABLE`, `MSIX_PBA`, vendor-specific, AER, ARI, and any following VF7 fields are in the next chunk.
- Earlier chunks are needed to verify the full VF4 standard config-space fields and to compare VF4's complete layout against VF5/VF6.
- Later chunks are needed to confirm whether VF7 continues to match the VF5/VF6 AER and ARI patterns.
- Register offsets, reset values, access permissions, and read/write side effects are outside this mask header range.
- Actual driver call sites are outside this chunk, so this report cannot identify which macros are used during initialization, SR-IOV enablement, interrupt setup, FLR handling, link training, or AER servicing.
