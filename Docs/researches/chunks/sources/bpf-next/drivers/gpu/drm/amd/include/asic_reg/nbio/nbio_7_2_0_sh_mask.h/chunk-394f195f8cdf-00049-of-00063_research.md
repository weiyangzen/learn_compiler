## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_sh_mask.h`

This chunk is a partial view of an AMDGPU ASIC register bitfield mask header for NBIO 7.2.0. It defines C preprocessor constants for register field shifts and masks, using the naming pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible region is entirely declarative: no functions, structs, includes, or executable logic appear in this chunk.

The visible symbols are concentrated around `BIFPLR3_1_*`, which appears to describe PCI/PCIe bridge, capability, error-reporting, power-management, lane equalization, lane margining, ESM, CCIX, DPC, ACS, VC, MSI, and related configuration-space style registers. Examples include:
- Basic PCI config fields: `COMMAND`, `STATUS`, `REVISION_ID`, `PROG_INTERFACE`, `SUB_CLASS`, `BASE_CLASS`, `HEADER`, `BIST`.
- Bridge resources: `SUB_BUS_NUMBER_LATENCY`, `IO_BASE_LIMIT`, `MEM_BASE_LIMIT`, `PREF_BASE_LIMIT`, `IRQ_BRIDGE_CNTL`.
- PCIe capability fields: `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `SLOT_*`, `ROOT_*`.
- PCIe extended capabilities: AER (`PCIE_UNCORR_ERR_*`, `PCIE_CORR_ERR_*`, `PCIE_ADV_ERR_CAP_CNTL`, header/TLP logs), VC, ACS, multicast, L1 PM substates, DPC, RP PIO, DLF, PHY 16GT, margining, ESM, and CCIX/ESM.
- Per-lane repeated definitions for lanes 0-15, especially equalization and margining controls/status.

Dependencies are implicit rather than expressed in this chunk. Consumers must combine these masks with separately defined register addresses and register access helpers elsewhere in the AMDGPU driver. The `L` suffix on constants makes them long integer literals, so callers should still use appropriately sized integer types when composing 32-bit register values.

Integration role: this file is ABI/hardware-interface relevant metadata. Driver code can use the masks and shifts to read, write, or decode hardware registers without hard-coded bit positions. Because these constants describe hardware-visible layout, correctness matters for link training, PCIe power management, error reporting, hotplug/slot handling, MSI, ACS isolation, DPC containment, and diagnostic logging.

Risks:
- A wrong mask or shift can silently program the wrong hardware bit.
- Many fields have repeated lane-specific definitions; copy/paste or generator errors would be easy to miss.
- Some names include duplicated suffixes such as `..._MASK__..._MASK`, matching the generated naming style but easy to misuse visually.
- Reserved fields are exposed as full masks in some registers; consumers should avoid writing reserved bits unless hardware documentation requires it.
- This chunk starts and ends mid-file, so include guards, register address definitions, neighboring variants, and generation provenance are not visible.

Study notes: treat this as generated register schema, not hand-authored driver logic. To understand actual behavior, trace references to these macros in AMDGPU NBIO/PCIe code and pair them with the matching register address header. For maintenance, verify any edits against the authoritative ASIC register specification or generator input rather than adjusting masks manually.
