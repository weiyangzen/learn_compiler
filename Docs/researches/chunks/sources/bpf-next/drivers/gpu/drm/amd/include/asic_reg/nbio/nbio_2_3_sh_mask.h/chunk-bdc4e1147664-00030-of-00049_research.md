## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`

This chunk is a hardware register bitfield mask/shift header for AMD DRM NBIO 2.3 BIF PCI configuration space. It contains only C preprocessor definitions, no functions, types, storage, includes, or executable logic visible here.

Important symbols are highly regular macros of the form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. The visible range covers the tail of `BIF_CFG_DEV0_EPF0_VF19_0_*`, then mostly complete repeated blocks for `VF20`, `VF21`, and the beginning of `VF22`. Each address block defines PCI/PCIe configuration fields for a virtual-function-like namespace named `BIF_CFG_DEV0_EPF0_VF##_0_*`.

The defined register groups include:

- Basic PCI config: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, class codes, cache line, latency, header, BIST.
- BAR and ROM fields: `BASE_ADDR_1` through `BASE_ADDR_6`, `ROM_BASE_ADDR`.
- Capability pointers and standard PCIe capability layout: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, and their version 2 variants.
- Interrupt capabilities: MSI fields such as `MSI_MSG_CNTL`, `MSI_MSG_ADDR_LO/HI`, `MSI_MSG_DATA`, mask/pending registers, plus MSI-X table/PBA fields.
- Extended PCIe capabilities: vendor-specific capability/header, AER capability list, uncorrectable/correctable error status/mask/severity, AER control, TLP header/prefix logs.
- Address translation and routing capabilities: ATS and ARI capability/control fields.

Dependencies are implicit: consumers must include this header and combine these masks/shifts with register read/write helpers elsewhere. The file itself depends only on the C preprocessor. The constants encode a hardware-facing ABI: field positions such as `BIF_CFG_DEV0_EPF0_VF20_0_COMMAND__BUS_MASTER_EN_MASK 0x0004L` or `BIF_CFG_DEV0_EPF0_VF20_0_DEVICE_CNTL__INITIATE_FLR_MASK 0x8000L` are not arbitrary software choices.

Integration role: this header gives driver code symbolic names for decoding and programming NBIO/BIF PCIe config registers. The repeated VF blocks let common code address equivalent fields across many function instances by selecting the appropriate macro set generated for that VF.

Risks:

- This appears generated and very repetitive; manual edits are risky because one wrong mask or shift silently corrupts hardware programming.
- Many masks use `L` suffixes, including `0xFFFFFFFFL`; consumers should avoid assumptions about signedness/width and preferably operate with fixed-width unsigned register types.
- The chunk starts mid-definition context and ends truncated at `BIF_CFG_DEV0_EPF0_VF22_0_MSIX_MSG_CNTL__MSIX_TABLE_SIZE_MASK`, so completeness of include guards, surrounding macros, and the VF22 block cannot be assessed here.
- Field names like `*_MASK_MASK` are intentional by naming convention for registers whose field is itself named `*_MASK`; tooling must not “simplify” them.

Study notes: read these macros as a register map, not as logic. For any field, extract with `(value & FIELD_MASK) >> FIELD_SHIFT`; set by clearing `FIELD_MASK` and OR-ing `(field << FIELD_SHIFT) & FIELD_MASK`. Compare VF20/VF21/VF22 blocks structurally when validating generator output, since visible fields are mostly identical across VF instances.
