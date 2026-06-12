# Chunk Research: chunk_7d226f4ab849_0030

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`  
Line range: 71200-73620

## Scope

This chunk is a generated AMD NBIO 2.3 register-field mask/shift header slice. It contains only C preprocessor constants and register comment markers for PCI/PCIe configuration-space fields of NBIF/BIF virtual functions. There are no functions, structs, enums, variables, includes, branches, loops, or direct MMIO/config-space accesses in this range.

The visible line range starts at the final mask for `BIF_CFG_DEV0_EPF0_VF19_0_INTERRUPT_PIN`, then covers the rest of the `VF19_0` PCIe capability and advanced capability definitions, all visible definitions for `VF20_0` and `VF21_0`, and the beginning of `VF22_0`. It ends before the `NEXT_PTR_MASK` line for `BIF_CFG_DEV0_EPF0_VF22_0_PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`, so both boundaries are partial register blocks.

## APIs And Exports

The public API surface is a large macro namespace used by AMDGPU register/config helpers and generated register tables. Each field is exported as:

- `BIF_CFG_DEV0_EPF0_VF*_0_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF0_VF*_0_<REGISTER>__<FIELD>_MASK`

The `VF19_0` section visible here starts after basic PCI header fields and includes:

- Legacy PCI capability tail fields: `MIN_GRANT`, `MAX_LATENCY`, `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, and `LINK_STATUS`.
- PCIe Capability 2 registers: `DEVICE_CAP2`, `DEVICE_CNTL2`, `DEVICE_STATUS2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.
- MSI and MSI-X capability registers: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, MSI address/data/mask/pending registers including 64-bit variants, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, and `MSIX_PBA`.
- Vendor-specific and AER enhanced capability fields: `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`, `PCIE_VENDOR_SPECIFIC_HDR`, scratch registers, `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, uncorrectable/correctable error status/mask/severity, advanced error capability/control, header logs, TLP prefix logs, ATS capability/control, and ARI capability/control.

The `VF20_0` and `VF21_0` sections are complete repeated virtual-function PCI config layouts within this chunk. They include:

- Basic PCI config fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, revision/class code bytes, cache line, latency, header, BIST, BARs `BASE_ADDR_1` through `BASE_ADDR_6`, CardBus CIS pointer, subsystem IDs, ROM base address, capability pointer, interrupt line/pin, min grant, and max latency.
- PCIe capability, device/link capability, control, and status fields through PCIe Capability 2.
- MSI/MSI-X, vendor-specific enhanced capability, AER, ATS, and ARI field groups matching the `VF19_0` tail.

The `VF22_0` section begins at line 73164 and is visible through the first two masks of `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`. It covers the same basic PCI, PCIe, MSI/MSI-X, and early vendor-specific capability fields as the prior virtual functions, but the vendor-specific enhanced capability list is incomplete in this chunk.

All exports are compile-time constants. This chunk does not define register offsets, accessors, reset values, access permissions, or valid enumerated meanings beyond field names and bit positions.

## Control Flow

There is no executable control flow. The implied consuming flow is:

1. AMDGPU/NBIO code includes this `*_sh_mask.h` header with the matching register-offset header.
2. Register helper macros or generated tables combine a register offset with the `__SHIFT` and `_MASK` constants from this file.
3. Callers extract fields from config reads or compose masked values for config writes/read-modify-write operations.
4. Runtime code outside this file performs sequencing for PCIe capability setup, SR-IOV virtual-function configuration, MSI/MSI-X programming, AER handling, ATS/ARI enablement, and link/device control.

The macros imply several hardware/software flows but do not implement them:

- Capability-list traversal via `CAP_ID`, `CAP_VER`, and `NEXT_PTR` fields.
- Device/link negotiation and control via payload size, read request size, ASPM/power-management, link retrain/disable, equalization, target speed, and status fields.
- Interrupt setup through MSI/MSI-X control, message address/data, table/PBA location, mask, and pending fields.
- Error reporting through AER uncorrectable/correctable status, mask, severity, header log, TLP prefix log, and ECRC capability/control fields.
- Address translation and routing features through ATS and ARI capability/control fields.

## State And Data Model

This chunk has no software-owned mutable state. It describes bit layout for hardware or PCI configuration state exposed per virtual function.

Important state groups represented here include:

- PCI command/status state: I/O, memory, bus-master, SERR, interrupt disable, parity/error/status bits, and capability-list presence.
- Identity and resource mapping state: vendor/device IDs, revision/class bytes, BAR masks, ROM base, subsystem IDs, and capability pointers.
- PCIe endpoint capability state: max payload support/size, extended tags, phantom functions, no-snoop, relaxed ordering, FLR support/initiation, LTR, OBFF, atomic operations, completion timeout, FRS, and ten-bit tag support.
- Link state: supported/current link speed, link width, ASPM/power management, clock power management, link training, data-link active, bandwidth-management notifications, equalization status, crosslink/downstream presence, and DRS fields.
- Interrupt state: MSI enable/capability/multiple-message fields, MSI address/data/mask/pending fields, MSI-X table size/function mask/enable, table BIR/offset, and PBA BIR/offset.
- Reliability/error state: AER status/mask/severity fields for data-link, surprise-down, poisoned TLP, flow-control, completion timeout/abort, unexpected completion, receiver overflow, malformed TLP, ECRC, unsupported request, ACS violation, internal error, multicast blocked TLP, atomic egress blocking, and TLP prefix blocking; plus correctable receive/bad TLP/bad DLLP/replay/advisory/header-overflow fields.
- Advanced virtualization/translation state: ATS invalidate queue depth, page-aligned request, global invalidate support, STU, ATC enable, and ARI function-group/next-function controls.

The repeated `VF20_0`, `VF21_0`, and `VF22_0` prefixes show that these definitions are instance-specific for virtual-function configuration windows. Code must keep the virtual-function index in the macro name aligned with the register offset selected by the companion address header.

## Dependencies

The chunk depends only on the C preprocessor syntactically, but it is useful only with surrounding AMDGPU generated-register infrastructure:

- The matching `nbio_2_3_offset.h` or related address header that defines offsets for the same `BIF_CFG_DEV0_EPF0_VF*_0_*` register names.
- AMDGPU/NBIO helper macros that expect the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming convention for masked reads/writes.
- PCI, PCIe, SR-IOV, MSI/MSI-X, AER, ATS, and ARI management code outside this header that supplies access ordering, locking, validation, and policy.
- The rest of this generated file for neighboring virtual functions and for the partial registers cut by this chunk.
- Hardware register database or ASIC documentation for reset values, read/write permissions, write-one-to-clear behavior, reserved-bit handling, and valid field values.

No local include or symbol dependency is declared in this range because the file is a generated macro catalog.

## Risks And Invariants

- Exact bit layout is the main invariant. A wrong mask or shift can compile cleanly while causing config writes to alter adjacent PCIe control, error, or interrupt fields.
- Shift/mask pairs must remain synchronized and retain their generated names. Token-pasting consumers can fail or target the wrong field if the macro spelling changes.
- This range starts in the middle of `BIF_CFG_DEV0_EPF0_VF19_0_INTERRUPT_PIN`; the corresponding `__SHIFT` is immediately before the chunk and must be merged from the previous chunk for a complete register view.
- This range ends in the middle of `BIF_CFG_DEV0_EPF0_VF22_0_PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`; `NEXT_PTR_MASK` and subsequent vendor-specific/AER/ATS/ARI definitions are outside this chunk.
- Repeated virtual-function blocks are highly similar. Copying a `VF20_0` mask into `VF21_0` or `VF22_0` code could compile but access the wrong generated register constant or config window.
- Many fields are control bits with side effects or status bits with special write semantics in PCIe hardware, especially FLR initiation, link retraining, error status, mask/severity registers, MSI/MSI-X enable/mask/pending, ECRC controls, ATS enable, and ARI controls. This header alone does not encode those access semantics.
- `L`-suffixed high-bit masks such as `0x80000000L` should be used through existing AMD register helpers to avoid signedness or width mistakes in new code.
- Reserved or opaque fields such as `DEVICE_STATUS2__RESERVED` should be preserved unless hardware documentation explicitly allows programming them.

## Unresolved Cross-Chunk References

- Lines before 71200 contain the start of `VF19_0` and the `BIF_CFG_DEV0_EPF0_VF19_0_INTERRUPT_PIN__INTERRUPT_PIN__SHIFT` definition, plus the earlier basic PCI header fields for `VF19_0`.
- Lines after 73620 contain `BIF_CFG_DEV0_EPF0_VF22_0_PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST__NEXT_PTR_MASK`, the rest of the `VF22_0` vendor-specific/AER/ATS/ARI definitions, and later virtual-function blocks.
- The address/offset definitions for these mask names are outside this `*_sh_mask.h` range and must be resolved from the companion NBIO 2.3 offset header.
- Runtime users that program or read these fields are outside the chunk, so sequencing and side-effect behavior must be resolved from AMDGPU NBIO/SR-IOV/PCIe code and hardware documentation during merged-file research.
