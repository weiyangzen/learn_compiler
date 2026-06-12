# Chunk Research: chunk_7e90e992fae9_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`  
Line range: 29012-29660

## Scope

This chunk is the final slice of the generated AMD NBIO 7.7.0 register-offset header. It exports C preprocessor constants only: `reg...` register-address macros and matching `reg..._BASE_IDX` macros. There are no functions, structs, data objects, branches, loops, locking operations, or direct MMIO/config-space accesses in this range.

The slice begins in the middle of the `nbio_nbif0_bif_cfg_dev2_epf0_bifcfgdecp` address block, covering the tail of EPF0 PCIe lane equalization and extended capability registers. It then defines a complete visible `DEV2_EPF1_1` endpoint-function register block and a complete visible `DEV2_EPF2_1` block through ARI capability/control. The chunk ends with the header's closing `#endif`, so this is also the physical end of the source file.

## Exported APIs and Macro Families

- EPF0 tail macros at lines 29012-29161 cover `regBIF_CFG_DEV2_EPF0_1_*` offsets for PCIe lane 13-15 equalization control, ACS, PASID, LTR, ARI, Data Link Feature, 16 GT PHY/link/equalization registers, and PCIe margining port/lane control/status registers.
- The EPF0 16 GT group includes `LINK_CAP_16GT`, `LINK_CNTL_16GT`, `LINK_STATUS_16GT`, local/RTM parity mismatch status registers, and lane 0-15 16 GT equalization control offsets. Multiple lanes intentionally share the same dword offset in groups of four.
- The EPF0 margining group includes `PCIE_MARGINING_ENH_CAP_LIST`, `MARGINING_PORT_CAP`, `MARGINING_PORT_STATUS`, and lane 0-15 `MARGINING_LANE_CNTL` / `MARGINING_LANE_STATUS` aliases. Each lane's control and status macro pair uses the same register offset for that lane.
- The EPF1 block starts at the address-block marker `nbio_nbif0_bif_cfg_dev2_epf1_bifcfgdecp` with base address comment `0xfffe12501000`. Its exported namespace is `regBIF_CFG_DEV2_EPF1_1_*`, with all visible `_BASE_IDX` values set to `5`.
- EPF1 covers standard PCI configuration registers: vendor/device ID, command/status, revision/class bytes, cache/latency/header/BIST fields, BAR1-BAR6, CardBus CIS pointer, adapter ID, ROM BAR, capability pointer, interrupt line/pin, min grant, and max latency.
- EPF1 also covers capability and extended-capability offsets for vendor capability, power management, PCIe capability, device/link capability/control/status, MSI, MSI-X, vendor-specific enhanced capability, AER status/mask/severity/log registers, TLP prefix logs, PCIe BAR sizing/control, power budget, Dynamic Power Allocation (DPA), ACS, PASID, and ARI.
- The EPF2 block starts at the address-block marker `nbio_nbif0_bif_cfg_dev2_epf2_bifcfgdecp` with base address comment `0xfffe12502000`. Its exported namespace is `regBIF_CFG_DEV2_EPF2_1_*`, again with all visible `_BASE_IDX` values set to `5`.
- EPF2 mirrors the EPF1 register-family layout from standard PCI config registers through vendor/power/PCIe/MSI/MSI-X/vendor-specific/AER/TLP-prefix/BAR/power-budget/DPA/ACS/PASID/ARI offsets. Its final visible macros are `regBIF_CFG_DEV2_EPF2_1_PCIE_ARI_CNTL` and `_BASE_IDX`.

## Control Flow and Programming Model

There is no runtime control flow in this chunk. The only "flow" is the generated declaration order of hardware register offsets inside address blocks:

1. The range completes the EPF0 extended PCIe capability area.
2. It opens the EPF1 address block and enumerates standard PCI config space followed by capability and extended capability offsets.
3. It opens the EPF2 address block and repeats the same generated structure.
4. It closes the header guard with `#endif`.

Driver code elsewhere can use these macros with AMDGPU register access helpers to compute an encoded NBIO register address and select the register base index. For example, consumers are expected to pair `regBIF_CFG_DEV2_EPF1_1_LINK_CNTL` or `regBIF_CFG_DEV2_EPF2_1_PCIE_UNCORR_ERR_STATUS` with masks/shifts from companion `*_sh_mask.h` headers or with generic field helpers. This header itself does not provide the read/write helpers, bit masks, field encodings, access widths, ordering rules, or legal programming sequences.

## State Represented

The macros describe hardware-visible PCI/PCIe configuration state for NBIO/BIF device 2 endpoint functions, not software-owned state.

- PCI identity and enumeration state: vendor ID, device ID, revision ID, programming interface, subclass, base class, header type, BIST, BARs, ROM BAR, capability pointer, subsystem adapter ID, and interrupt routing fields.
- Command/status state: command and status register offsets for access enables, bus mastering, interrupt status/disable, capability-list status, error reporting, and transaction state as interpreted by companion field definitions.
- Power-management state: PMI capability/status-control offsets, power budget capability/data selection/data, and DPA capability/status/control/substate allocation offsets.
- PCIe link/device state: PCIe capability header, device capability/control/status, device capability/control/status 2, link capability/control/status, and link capability/control/status 2.
- Interrupt state: MSI and MSI-X capability list, control, message address/data, mask, pending, table, and pending-bit-array offsets.
- Error and diagnostics state: AER enhanced capability list, uncorrectable/correctable error status and masks, uncorrectable severity, AER capability/control, header logs, and TLP prefix logs.
- Virtualization/isolation-related capability state: ACS capability/control, PASID capability/control, and ARI capability/control offsets.
- EPF0 advanced link state: lane equalization, 16 GT link/equalization/parity status, Data Link Feature, LTR, margining port/lane controls, and margining status.

## Dependencies and Consumers

This chunk depends only on the C preprocessor and the include guard opened earlier in the file. It is generated register metadata; all behavior comes from consumers that include this header.

The main dependencies for correct use are companion generated headers in the same ASIC register family, especially field-mask headers that define bit positions and masks for the register names in this offset header. The `_BASE_IDX` constants also imply dependency on AMDGPU register access infrastructure that understands NBIO base-index selection; every visible `_BASE_IDX` in this chunk is `5`.

Expected consumers are AMDGPU NBIO, BIF, PCIe, reset, error-reporting, virtualization, and device-enumeration paths that need ASIC-specific offsets for device 2 endpoint functions. The macros have no type safety: using an EPF1 offset with EPF2 field masks, or using an EPF0 advanced-link register in the wrong endpoint context, will compile if the macro names are visible.

## Risks

- This chunk begins at line 29012 in the middle of the EPF0 address block. EPF0 lane 0-12 equalization and the earlier standard PCI/PCIe config offsets are outside this range, so EPF0 cannot be summarized as complete from this chunk alone.
- Register names in this header are offsets only. They do not say whether a register is read-only, write-only, write-one-to-clear, sticky, reset-sensitive, or controlled by firmware/hypervisor policy.
- Several macros intentionally alias the same offset because multiple fields live in the same config dword: examples include vendor/device ID, command/status, class-code bytes, device control/status, link control/status, MSI data variants, DPA status/control, ACS cap/control, PASID cap/control, ARI cap/control, and lane control/status pairs. Consumers must use the correct companion masks and preserve unrelated bits.
- Lane-oriented registers compress multiple lanes into shared dwords. EPF0 16 GT equalization lanes 0-3, 4-7, 8-11, and 12-15 share four offsets; DPA substate allocations also share offsets in groups. Incorrect indexing assumptions can overwrite neighboring lane/substate fields.
- All visible base indexes are literal `5`. If the surrounding register access layer changes base-index mapping or uses a different NBIO instance, these constants alone cannot detect the mismatch.
- The encoded register-address constants are large 64-bit-looking hex literals such as `0x3fff80900400`; consumers and tooling must avoid truncating them to 32-bit intermediate types.
- EPF1 and EPF2 are highly repetitive. Copy/paste mistakes in callers can silently target the wrong endpoint function because the macro families differ mainly by `EPF1` versus `EPF2` and by address offset.
- The chunk closes the file at line 29660. Any missing field-mask, reset-value, or semantic documentation must come from other files, not later lines of this source.

## Unresolved Cross-Chunk References

- Earlier chunks are required for the opening include guard, file-level license context, all earlier NBIO address blocks, and the beginning of the `DEV2_EPF0_1` block.
- The immediate prior lines before 29012 define EPF0 lane 0-12 PCIe equalization macros and DPA/link registers that complete the EPF0 capability sequence visible here.
- Companion `nbio_7_7_0_sh_mask.h` style headers are required to map these offsets to bit fields; this chunk provides no masks or shifts.
- Driver implementation files are required to resolve legal values, register access methods, reset sequencing, error clear semantics, polling requirements, SR-IOV or endpoint ownership, and whether EPF1/EPF2 are always present on every ASIC/package configuration.
- There is no later source chunk for this file after line 29660 because this range includes the closing `#endif`.
