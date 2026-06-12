# Chunk Research: chunk_2f1016fe1545_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h`  
Line range: 2480-4912

## Scope

This chunk is a generated-style AMD NBIO 7.11.0 register offset header segment. It contains preprocessor `#define` constants only: no functions, types, executable statements, or runtime branches. The visible API surface is the set of exported macro names that map NBIF/BIF PCI/PCIe configuration register symbols to numeric offsets, plus paired `*_BASE_IDX` macros. Every `*_BASE_IDX` value in this line range is `5`.

The chunk starts inside the tail of the previous address block, with three remaining `regBIF_CFG_DEV0_EPF2_0_*` router capability definitions at offsets `0x1095c` through `0x1095e`, then covers complete or partial address blocks for `DEV0_EPF3` through `DEV1_EPF1`.

## Address Blocks and Macro Families

Visible address blocks:

- Previous chunk tail, no local `addressBlock` header in this range: `regBIF_CFG_DEV0_EPF2_0_PCIE_RTR_ENH_CAP_LIST`, `RTR_DATA1`, and `RTR_DATA2`.
- `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp`, base address comment `0x10143000`, macro offsets `0x10c00` through `0x10d5e`.
- `nbio_nbif0_bif_cfg_dev0_epf4_bifcfgdecp`, base address comment `0x10144000`, macro offsets `0x11000` through `0x1115e`.
- `nbio_nbif0_bif_cfg_dev0_epf5_bifcfgdecp`, base address comment `0x10145000`, macro offsets `0x11400` through `0x1155e`.
- `nbio_nbif0_bif_cfg_dev0_epf6_bifcfgdecp`, base address comment `0x10146000`, macro offsets `0x11800` through `0x1195e`.
- `nbio_nbif0_bif_cfg_dev0_epf7_bifcfgdecp`, base address comment `0x10147000`, macro offsets `0x11c00` through `0x11d5e`.
- `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp`, base address comment `0x10101000`, macro offsets `0x0400` through `0x055e`.
- `nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp`, base address comment `0x10148000`, macro offsets `0x12000` through `0x1215e`.
- `nbio_nbif0_bif_cfg_dev1_epf1_bifcfgdecp`, base address comment `0x10149000`, beginning at `0x12400` and continuing through `regBIF_CFG_DEV1_EPF1_0_PCIE_VF_RESIZE_BAR2_CNTL` at `0x12534` before the chunk ends.

The repeated endpoint-function blocks expose standard PCI configuration fields and PCIe extended capabilities: vendor/device IDs, command/status, class and revision fields, BARs, ROM base address, capability pointers, interrupt fields, vendor-specific capabilities, power management, PCIe capability/device/link registers, MSI/MSI-X, SATA capability/index/data registers, advanced error reporting, TLP prefix logs, resizable BAR capability/control registers, power budget, DPA, ACS, PASID, ARI, SR-IOV fields, VF BARs, router capability fields, data link feature, 16 GT/s PHY/link registers, lane equalization controls, and lane margining controls.

The `DEV1_RC0` root-complex block uses the same macro style but has root-port-specific fields such as bridge bus numbering, I/O and memory windows, prefetch windows, bridge control, slot capability/control/status, root control/capability/status, latency tolerance reporting, DLF, 16 GT/s PHY/link controls, per-lane equalization, margining controls/status, and router capability data.

## API Surface

The exported API is entirely macro-based. Consumers include this header and pass symbols such as `regBIF_CFG_DEV1_RC0_VENDOR_ID` or `regBIF_CFG_DEV1_EPF0_0_LINK_CNTL` to AMDGPU register access helpers that expect register offsets and a base-index selector. This chunk contributes 1201 non-`BASE_IDX` register offset macros and 1200 paired `*_BASE_IDX` macros.

Most register symbols are paired with a same-named base-index macro, for example:

- `regBIF_CFG_DEV0_EPF3_0_VENDOR_ID` and `regBIF_CFG_DEV0_EPF3_0_VENDOR_ID_BASE_IDX`
- `regBIF_CFG_DEV1_RC0_LINK_STATUS_16GT` and `regBIF_CFG_DEV1_RC0_LINK_STATUS_16GT_BASE_IDX`
- `regBIF_CFG_DEV1_EPF1_0_PCIE_SRIOV_VF_BASE_ADDR_5` and `regBIF_CFG_DEV1_EPF1_0_PCIE_SRIOV_VF_BASE_ADDR_5_BASE_IDX`

The visible exception is the first register macro at line 2480, `regBIF_CFG_DEV0_EPF2_0_PCIE_RTR_ENH_CAP_LIST`; its `*_BASE_IDX` partner is visible at line 2481, so the apparent count mismatch is from chunk boundary accounting rather than a missing pair.

## Control Flow and Data Flow

There is no executable control flow in this chunk. Compile-time data flow is simple textual substitution:

1. A C source or another header includes `nbio_7_11_0_offset.h`.
2. Register access code references a `regBIF_CFG_*` macro for the register offset.
3. The associated `*_BASE_IDX` macro selects the MMIO/register aperture base used by generated AMD register access helpers.
4. Field layout, if needed, must come from companion mask/shift definitions, not from this offset header.

Several symbolic fields intentionally share one offset because they represent bitfields in the same PCI configuration dword. Examples visible in this chunk include `VENDOR_ID` and `DEVICE_ID` at the same offset, `COMMAND` and `STATUS` at the same offset, `DEVICE_CNTL` and `DEVICE_STATUS` at the same offset, MSI 32-bit/64-bit aliases that overlap, ACS/PASID/ARI capability and control fields that share offsets, and lane control/status fields packed per register.

## State

The chunk defines static compile-time constants only. It does not allocate storage, mutate runtime state, or define persistent state machines. The meaningful hardware state represented by the constants lives in the NBIO/NBIF PCIe configuration space of the ASIC. Software using these macros may read or write live hardware registers, but those side effects are outside this header.

Important state categories represented by the names include:

- PCI identity/configuration state: IDs, command/status, class code, BARs, ROM base, interrupt routing, and bridge windows.
- PCIe link/device state: device/link capabilities, control, status, 16 GT/s registers, equalization, DLF, and margining.
- Error state: advanced error reporting status/masks/severity, header logs, and TLP prefix logs.
- Interrupt state: MSI and MSI-X message control, address/data, mask, pending bits, table, and PBA.
- Virtualization/isolation state: ACS, PASID, ARI, SR-IOV, VF BARs, and VF resizable BAR controls.
- Power-related state: power management, power budget, DPA, and latency tolerance reporting.

## Dependencies and Integration

This header is directly included by `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_11.c` and by DC resource files for DCN 3.5/3.5.1. The companion file `nbio_7_11_0_sh_mask.h` is the likely source for bit shifts and masks for these offsets. Neighboring NBIO version headers, including `nbio_7_2_0_offset.h` and `nbio_7_7_0_offset.h`, define similar macro families, so consumers may rely on cross-version naming consistency.

The offset values are hardware contract data. They should remain synchronized with the ASIC register database and with any generated `*_sh_mask.h` field definitions. Because the same numeric offset can have multiple symbolic names, consumers must choose the symbol matching the intended bitfield, not infer field semantics from the offset alone.

## Risks

- A wrong offset or base index can make register access hit the wrong PCIe configuration dword or wrong aperture; this can break device discovery, link training, interrupt programming, virtualization setup, or error handling.
- Duplicate offsets are expected for packed PCI config fields. Automated deduplication or sorting that treats duplicates as accidental would corrupt the symbolic API.
- The chunk begins and ends mid-address-block: line 2480 depends on prior `DEV0_EPF2` context, and line 4912 stops in the `DEV1_EPF1` VF resizable BAR block. A merged report must not treat either boundary as a complete semantic endpoint.
- The comments label base addresses, while the macros hold register offsets used by AMD register helpers. Treating the comment base address and macro offset as directly interchangeable would be unsafe without understanding the access macro convention.
- Since this is generated hardware data, manual edits are high risk unless regenerated from the authoritative register specification.

## Unresolved Cross-Chunk References

- The `DEV0_EPF2` address block starts before this chunk; only the router capability tail is visible here.
- The `DEV1_EPF1` block continues after line 4912 with the rest of VF resizable BAR and likely subsequent capability definitions.
- Header guard closure and any later address blocks are outside this chunk.
- Bit-level semantics for all registers require the companion `nbio_7_11_0_sh_mask.h` and/or AMD hardware register documentation.
- Runtime behavior depends on consumers such as `nbio_v7_11.c` and display resource code that include this header; their register access patterns are outside this chunk.
