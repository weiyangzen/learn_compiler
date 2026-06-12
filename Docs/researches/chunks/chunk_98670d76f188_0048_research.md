# Chunk Research: chunk_98670d76f188_0048

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 115573-117994

## Scope

This chunk is a generated AMD NBIO 2.3 register field-mask header slice. It exports C preprocessor constants only: `__SHIFT` bit positions and `_MASK` bit masks for BIF PCI configuration-space registers under the `BIF_CFG_DEV0_EPF0_VF*_1_*` namespaces. There are no functions, structs, executable statements, loops, branches, locks, direct register reads, or direct register writes in this range.

The range starts at the VF24 interrupt-line register and continues through the rest of the visible VF24 PCIe capability, MSI/MSI-X, vendor-specific, AER, ATS, and ARI field definitions. It then contains complete generated blocks for VF25 and VF26. The range begins the VF27 block at its address-block marker and continues through the first field of `BIF_CFG_DEV0_EPF0_VF27_1_PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`, ending before that register's remaining fields.

## Exported APIs and Macro Families

The exported API is the macro namespace consumed by AMDGPU/NBIO code and companion register headers. Each field normally appears as a pair:

- `BIF_CFG_DEV0_EPF0_VF<N>_1_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF0_VF<N>_1_<REGISTER>__<FIELD>_MASK`

This chunk contains 2,143 visible `#define` entries. The VF coverage is asymmetric because of chunk boundaries:

- VF24: tail of the block, from `INTERRUPT_LINE` through `PCIE_ARI_CNTL`.
- VF25: complete block under `nbio_nbif0_bif_cfg_dev0_epf0_vf25_bifcfgdecp`.
- VF26: complete block under `nbio_nbif0_bif_cfg_dev0_epf0_vf26_bifcfgdecp`.
- VF27: beginning of the block under `nbio_nbif0_bif_cfg_dev0_epf0_vf27_bifcfgdecp`, from `VENDOR_ID` through only `PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST__CAP_ID__SHIFT`.

For complete VF25 and VF26 blocks, the standard PCI configuration fields include vendor/device IDs, command/status, revision and class-code bytes, cache-line and latency bytes, header and BIST fields, BAR1-BAR6 base-address fields, CardBus CIS pointer, subsystem adapter IDs, ROM base address, capability pointer, interrupt line/pin, and min-grant/max-latency bytes.

The PCIe capability fields include capability-list headers, `PCIE_CAP`, device capability/control/status, link capability/control/status, device capability/control/status 2, and link capability/control/status 2. These expose payload size, read-request size, FLR, error-reporting enables, relaxed ordering, no-snoop, completion timeout, ARI forwarding, atomic operation controls, ID-based ordering, LTR, OBFF, 10-bit tag controls, TLP prefix controls, supported link speeds, link width, ASPM/power-management controls, retraining, equalization, deemphasis, DRS, RTM presence, and data-link status bits.

Interrupt capability fields cover MSI and MSI-X: capability-list IDs and next pointers, MSI enable and multi-message fields, 64-bit MSI support, per-vector masking support, MSI message address/data, mask and pending registers, MSI-X table size, function mask, MSI-X enable, table BIR/offset, and PBA BIR/offset.

Extended capability fields cover vendor-specific capability headers and scratch registers, PCIe Advanced Error Reporting capability headers, uncorrectable error status/mask/severity fields, correctable error status/mask fields, AER capability/control fields, header logs, TLP prefix logs, ATS capability/control, and ARI capability/control.

## Control Flow and Programming Model

There is no runtime control flow in this chunk. The programming model is implicit: driver code includes this header with companion offset/base-index headers, reads or composes register values elsewhere, applies the masks and shifts from this file, and writes or decodes the appropriate BIF config-space fields.

Visible operational flows represented by the masks include PCI enumeration/resource setup, command/status management, PCIe device and link setup, interrupt programming through MSI/MSI-X capabilities, AER error classification and logging, ATS enablement, and ARI function-group control. The header itself does not enforce sequencing, access permissions, legal encodings, or read-modify-write preservation; those rules must be implemented by consumers.

## State Represented

The macros describe hardware-visible configuration state for NBIO/BIF virtual functions:

- Identity and enumeration state: vendor ID, device ID, revision, class code, header type, BIST, subsystem IDs, and capability pointers.
- Resource mapping state: BARs, ROM base address, CardBus CIS pointer, interrupt line/pin, cache-line size, latency timer, min grant, and max latency.
- PCI command/status state: I/O and memory access enables, bus mastering, parity/SERR behavior, interrupt disable/status, capability-list presence, abort/error indicators, DEVSEL timing, and readiness bits.
- PCIe device/link state: payload/read-request sizing, FLR support/initiation, transaction pending status, link speed/width, ASPM and clock power-management controls, link retraining, data-link active status, bandwidth notifications, equalization, deemphasis, and DRS-related bits.
- Extended PCIe feature state: completion timeout, ARI, atomic operations, ID-based ordering, LTR, OBFF, 10-bit tags, end-to-end TLP prefixes, emergency power reduction, FRS, supported link speeds, SKP ordered-set support, RTM presence, and crosslink fields.
- Interrupt state: MSI/MSI-X enablement, vector count fields, message addresses/data, mask and pending bitmaps, MSI-X table and PBA locations.
- Error and diagnostic state: AER uncorrectable/correctable status, masks and severity selectors, ECRC capability/control, first-error pointer, header logs, TLP prefix logs, and vendor-specific scratch fields.
- ATS/ARI state: invalidate queue depth, page-aligned/global invalidate support, STU, ATC enablement, ARI next-function fields, ARI ACS function group capability, and ARI control selectors.

## Dependencies and Consumers

This slice depends only on the C preprocessor and the generated AMD register-header naming convention. It is useful only when paired with companion NBIO 2.3 address definitions, such as the matching offset/base-index header, because this file provides field layouts but not register addresses or access helpers.

Expected consumers are AMDGPU NBIO, BIF, PCIe, and SR-IOV paths that select a virtual-function register address and use these masks/shifts to preserve, set, clear, or decode fields. The macros have no type safety; the `VF24`, `VF25`, `VF26`, and `VF27` namespaces must be matched manually with the corresponding register address namespace by the caller or generated code.

The repeated layouts imply this file was generated from a register database. Field names, widths, and masks are therefore data contracts with the hardware description rather than local handwritten logic.

## Risks and Edge Cases

- The range starts in the middle of VF24. Earlier VF24 identity, command/status, BAR, subsystem, ROM, and capability-pointer definitions are outside this chunk, so VF24 is not complete here.
- The range ends in the middle of `BIF_CFG_DEV0_EPF0_VF27_1_PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`. Only `CAP_ID__SHIFT` is visible; `CAP_VER`, `NEXT_PTR`, masks, and all later VF27 vendor-specific, AER, ATS, and ARI fields continue after this chunk.
- Register names that already include `MASK` produce generated names with a doubled suffix, such as `PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK`. Consumers must distinguish the hardware register name from the field-mask suffix.
- Many fields are write-sensitive controls or status bits: bus mastering, memory access, interrupt disable, FLR initiation, link retraining, completion timeout, MSI/MSI-X enables, AER masks/severity, ATS enable, and ARI controls. Incorrect read-modify-write handling can alter unrelated PCIe configuration state.
- Multi-bit fields expose bit width and position, not valid values or units. Payload size, read request size, link speed, link width, ASPM, completion timeout, OBFF, function groups, capability pointers, and offsets need PCIe and AMD hardware context.
- Status and log fields may have access semantics not visible in this header, including read-only, write-one-to-clear, sticky, virtualized, or hypervisor-controlled behavior.
- Repeated VF blocks increase copy/paste risk. A valid macro from VF25 or VF26 can compile while being paired with the wrong VF register address.

## Unresolved Cross-Chunk References

- Lines before 115573 contain the beginning of the VF24 block, including the VF24 address-block marker and standard PCI configuration fields needed to describe VF24 fully.
- Lines after 117994 complete `BIF_CFG_DEV0_EPF0_VF27_1_PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST` and continue the remaining VF27 vendor-specific, AER, ATS, and ARI definitions.
- Companion NBIO 2.3 offset/default headers are required to bind these field masks to concrete register offsets and reset/default values.
- Driver source outside this generated header is required to resolve legal encodings, ownership rules for SR-IOV virtual functions, write-clear behavior, polling and timeout expectations, locking, and sequencing around FLR, link retraining, AER handling, MSI/MSI-X programming, ATS, and ARI.
