## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO register field header. It defines C preprocessor macros for bit shifts and masks for PCI/PCIe configuration-space registers exposed through NBIO/BIF virtual-function config blocks. The visible portion covers the tail of `VF24`, full repeated blocks for `VF25` and `VF26`, and the beginning of `VF27`; the chunk starts and ends mid-file.

Important symbols are all `#define`s following the pattern:

`BIF_CFG_DEV0_EPF0_VF<N>_1_<REGISTER>__<FIELD>__SHIFT`  
`BIF_CFG_DEV0_EPF0_VF<N>_1_<REGISTER>__<FIELD>_MASK`

Visible register groups include standard PCI config fields such as `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision/header/BIST fields, BARs `BASE_ADDR_1` through `BASE_ADDR_6`, ROM base, capability pointer, interrupt line/pin, and subsystem adapter IDs. PCIe capability fields include `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, plus PCIe Gen2-style `DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, and `LINK_STATUS2`.

The chunk also defines interrupt and advanced capability masks for MSI/MSI-X, vendor-specific enhanced capabilities, Advanced Error Reporting, ATS, and ARI. AER-related macros cover uncorrectable error status/mask/severity bits such as `DLP_ERR`, `CPL_TIMEOUT`, `UNEXP_CPL`, `ACS_VIOLATION`, `ATOMICOP_EGRESS_BLOCKED`, and `TLP_PREFIX_BLOCKED`, plus correctable errors like `RCV_ERR`, `BAD_TLP`, `BAD_DLLP`, replay errors, and header log overflow. ATS fields include invalidate queue depth, page-aligned requests, global invalidate support, STU, and ATC enable. ARI fields include forwarding/function-group capability and control bits.

Dependencies are implicit rather than expressed here: this header contributes constants consumed by AMDGPU NBIO/register access code elsewhere. It has no visible includes, functions, structs, or executable logic in this chunk. Its integration role is ABI/hardware-description support: code can compose, extract, or test register fields without hard-coded bit positions.

Risks are mostly maintenance and correctness risks from generated register data. The VF blocks are highly repetitive, so a single incorrect mask/shift would be hard to spot by review. Several masks use `L`-suffixed constants, including `0xFFFFFFFFL`; consumers must use compatible unsigned-width handling to avoid sign-extension or type surprises on unusual build targets. The final visible line is truncated at `BIF_CFG_DEV0_EPF0_VF27_1_MSI_MASK_64__MSI_MASK_64_MASK`, so this chunk alone is not sufficient to verify file completeness.

Study notes: treat this file as register metadata, not behavior. The `VF25`, `VF26`, and `VF27` blocks appear structurally identical in the visible region, differing mainly by VF index. When tracing driver behavior, search for these macro prefixes or the corresponding register names in NBIO/BIF access paths; the meaningful behavior will be in code that reads/writes registers using these masks.
