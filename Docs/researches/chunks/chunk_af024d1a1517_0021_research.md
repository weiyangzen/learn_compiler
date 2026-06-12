# Chunk Research: chunk_af024d1a1517_0021

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`

Line range: 48983-51443

## Scope

This chunk is part of a generated AMD NBIO 4.3.0 register field header. It contains C preprocessor constants only: each visible register field is represented as paired `__SHIFT` and `_MASK` macros for extracting, inserting, or testing bitfields in PCIe/NBIO configuration registers. There are no functions, types, storage definitions, inline helpers, includes, or runtime branches in this range.

The chunk spans these visible address blocks and macro families:

- Tail of `BIF_CFG_DEV0_EPF1` PCIe extended-function fields: LTR capability continuation, ARI, SR-IOV, SR-IOV VF BARs, and VF resizable BAR definitions.
- Full `addressBlock: nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp`, exposing `BIF_CFG_DEV0_EPF2_*` PCI configuration, PCIe capability, MSI/MSI-X, AER, BAR, power budget, DPA, ACS, PASID, and ARI masks.
- Full visible body of `addressBlock: nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp`, exposing parallel `BIF_CFG_DEV0_EPF3_*` masks for the same PCIe endpoint-function feature set.
- Start of `addressBlock: nbio_nbif0_rcc_dev0_RCCPORTDEC`, with private/root-complex control macros under `RCC_DEV0_1_*`.
- Start of `addressBlock: nbio_nbif0_rcc_ep_dev0_RCCPORTDEC`, with endpoint-side private PCIe controls under `RCC_EP_DEV0_1_*`.

## APIs and Macro Surface

The public surface in this chunk is entirely macro names and numeric constants. The naming convention is:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the already-shifted field mask.
- Register names are grouped by comment headers such as `//BIF_CFG_DEV0_EPF2_DEVICE_CAP2`; these comments are the only local structure.

EPF1 visible macros cover:

- `BIF_CFG_DEV0_EPF1_PCIE_LTR_CAP` latency fields, with max snoop and non-snoop latency value/scale masks.
- `BIF_CFG_DEV0_EPF1_PCIE_ARI_*` enhanced capability, ARI capability, and ARI control.
- `BIF_CFG_DEV0_EPF1_PCIE_SRIOV_*` capability/control/status, VF counts, first VF offset, stride, VF device id, supported/system page size, VF BAR base addresses, and migration state array offset.
- `BIF_CFG_DEV0_EPF1_PCIE_VF_RESIZE_BAR*` enhanced capability and repeated VF resizable BAR capability/control fields for BAR1 through BAR6.

EPF2 and EPF3 each define a broad PCIe endpoint-function register-map surface:

- Standard PCI configuration header fields: vendor/device id, command/status, revision/class fields, cache line, latency, header/BIST, BAR1-BAR6, CIS pointer, adapter/subsystem ids, ROM base, capability pointer, interrupt line/pin, min grant, and max latency.
- Power management fields: vendor capability list, PMI capability, PMI status/control, SBRN, FLADJ, and DBESL/DBESLD.
- PCIe base capability fields: PCIe capability list/capability, device capability/control/status, link capability/control/status, device capability/control/status 2, link capability/control/status 2.
- Interrupt fields: MSI capability/control, message address/data, extended message data, mask and pending registers, plus MSI-X capability/control/table/PBA.
- Vendor-specific PCIe enhanced capability fields: VSEC capability list, VSEC header, and scratch registers.
- Advanced Error Reporting fields: enhanced capability list, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, four TLP header log words, and four TLP prefix log words.
- Resizable BAR and power features: PCIe BAR enhanced capability, BAR1-BAR6 size capability/control, power budget capability/data select/data, DPA capability/status/control and eight substate power-allocation fields.
- Isolation/translation and function-routing features: ACS capability/control, PASID capability/control, and ARI capability/control.

`RCC_DEV0_1_*` macros expose root-complex/private controls:

- VDM support bits for MCTP, AMPTP, other VDM, and routing checks in RC mode.
- Bus-control bits for PMI IO/MEM/BM blocking, upstream/downstream PMI blocking, root error logging, poisoned completion logging, completion-abort/unsupported-request handling by priority/security class, and private max payload/read request size controls.
- Miscellaneous feature control bits for PFFLR CRS return behavior, ATC/PASID UR handling, ignore-UR options for transaction/page/invalidation requests, MSI/MSI-X pending clear behavior, BME checks, PSN/ECRC behavior, and poisoned-chain checks.
- Link controls for link-down entry/exit and software reset/TLS behavior, common link PME blocking, L1 idle DMA check, and L1 LTR timer.
- Requester ID restore, LTR L-switch latency, memory-hub arbitration, and PCIe margining parameter controls.

`RCC_EP_DEV0_1_*` macros expose endpoint-private controls:

- Scratch register and endpoint PCIe control bits for UR reporting, malformed atomic operations, and LTR-message UR handling.
- Interrupt enable/status fields for correctable, nonfatal, fatal, user-detected, miscellaneous, and power-state-change events.
- RX, bus, and config decode controls, including hidden-register decode enables for Gen2 through Gen5.
- TX LTR policy bits, strap bits for 64-bit addressing and TPH support, F0 DPA capability/latency/control and substate allocation fields, PME service timer, reserved register mask, and the beginning of TX control fields.

## Control Flow

There is no executable control flow in this chunk. All downstream behavior is determined by code elsewhere that includes this header and uses these constants to compose MMIO/config-space read-modify-write operations.

The only "flow" visible in the text is generated register ordering:

1. The chunk continues EPF1 PCIe extended capabilities from a prior chunk.
2. It defines the complete visible EPF2 function block, progressing from PCI config header fields through PM, PCIe capabilities, interrupts, AER, resizable BAR, power, DPA, ACS, PASID, and ARI.
3. It repeats the same pattern for EPF3.
4. It switches from PCI config-space-style endpoint function macros to RCC private root-complex and endpoint control registers.
5. It ends inside the `RCC_EP_DEV0_1_EP_PCIE_TX_CNTL` register, after shift macros and before the matching masks.

## State and Data Model

This chunk defines no C variables and owns no runtime state. The state it describes is hardware state encoded in register fields:

- Capability state: PCIe/PM/MSI/MSI-X/AER/DPA/ACS/PASID/ARI capability presence, versions, next pointers, supported widths/speeds/sizes, and feature support bits.
- Control state: enable bits for memory/bus mastering, error reporting, FLR, LTR, ARI, atomic operations, ID-based ordering, MSI/MSI-X, DPA substates, ACS routing/blocking, PASID, and RCC private policy.
- Status state: PCI status/error bits, PCIe link status, device status, AER status bits, MSI pending bits, DPA status, and endpoint interrupt status.
- Address/data state: BAR values, ROM base, MSI addresses/data, MSI-X table/PBA locations, TLP header/prefix logs, SR-IOV VF base addresses, and requester-id restoration fields.

Consumers must treat masks as hardware contract values. The macros do not enforce access width, read/write permissions, write-one-to-clear semantics, reserved-bit preservation, or ordering requirements.

## Dependencies and Integration Points

This header depends on the C preprocessor and on external code to supply register addresses, accessors, and value composition helpers. The corresponding address constants are likely in the paired NBIO register offset header for the same ASIC family, while these macros supply only bit positions and masks.

The macro names are part of the AMDGPU/NBIO generated register namespace. They are expected to integrate with AMDGPU code that:

- Includes ASIC register headers selected for NBIO 4.3.0.
- Reads or writes PCIe configuration, SR-IOV, AER, DPA, ACS, PASID, ARI, and RCC private registers.
- Uses standard bitfield idioms such as `(value & MASK) >> SHIFT` or helper macros that combine masks/shifts.

There are no local include guards visible in this chunk, no local conditional compilation, and no direct dependency declarations.

## Risks and Edge Cases

- Boundary truncation: the first visible lines are `BIF_CFG_DEV0_EPF1_PCIE_LTR_CAP` field macros without the opening register comment in this chunk. The report for the previous chunk must cover the start of that register.
- Boundary truncation: the last visible register, `RCC_EP_DEV0_1_EP_PCIE_TX_CNTL`, includes only `TX_SNR_OVERRIDE`, `TX_RO_OVERRIDE`, and `TX_F0_TPH_DIS` shift macros. Its masks and additional fields begin after line 51443 and must be merged from the next chunk.
- Generated-name fragility: macro consumers rely on exact register and field names. Any manual rename, typo, or duplicate-generation issue would break compile-time references silently until a use site is compiled.
- Mask/shift pairing risk: many fields have similar names across EPF1, EPF2, and EPF3. Using an EPF2 mask with an EPF3 register, or a PF/VF BAR macro with the wrong register family, would compile but access the wrong field contract.
- Access semantics are not encoded. AER status, PCI status, MSI pending, interrupt status, FLR, link retrain, and error-log fields may have write-one-to-clear, latch, or hardware side-effect behavior that cannot be inferred from this header alone.
- Reserved and full-width fields are exposed as masks such as `0xFFFFFFFFL` or `0xFFFFL`. Callers must preserve reserved bits according to the hardware spec and paired access logic.
- Some masks use signed `long` suffix constants (`L`) with high bits set, for example `0x80000000L` and `0xFFFFFFFFL`. Kernel code generally handles this, but consumers should avoid narrowing or signed comparisons that reinterpret these masks incorrectly.
- The repeated EPF2/EPF3 blocks are nearly parallel. Copy-paste updates in downstream code can accidentally configure only one function or can duplicate EPF2 constants where EPF3 constants are required.

## Unresolved Cross-Chunk References

- The opening EPF1 LTR capability context starts before line 48983. Earlier chunks should identify the register comment/address context and any fields preceding `LTR_MAX_S_LATENCY_VALUE`.
- EPF1 base PCI/PCIe capability definitions before the LTR/ARI/SR-IOV tail are outside this chunk.
- The full ASIC register address definitions corresponding to these shift/mask macros are outside this file range and likely live in a paired `*_d.h` or register offset header.
- The end of `RCC_EP_DEV0_1_EP_PCIE_TX_CNTL` and subsequent RCC endpoint registers continue after line 51443. At minimum, the next chunk supplies `TX_F1_TPH_DIS`, `TX_F2_TPH_DIS`, and all visible masks for `TX_SNR_OVERRIDE`, `TX_RO_OVERRIDE`, and TPH-disable fields.
- Runtime meaning for RCC private fields such as hidden-register decode, link-down TLS resets, margining controls, and error logging must be resolved from adjacent chunks, hardware documentation, or AMDGPU access code using these macros.
