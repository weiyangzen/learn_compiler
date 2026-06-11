## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`

This chunk is an AMDGPU NBIO 4.3.0 register field header. It defines C preprocessor constants for register bit shifts and masks, mostly for PCIe/BIF configuration space fields exposed through NBIO `BIF_CFG_DEV0_EPF0` virtual-function address blocks. The visible content is data-only: no functions, structs, or executable logic.

Important symbol pattern:

- `BIF_CFG_DEV0_EPF0_VF{0,1,2,3}_0_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF0_VF{0,1,2,3}_0_<REGISTER>__<FIELD>_MASK`

The chunk covers the tail of VF0 and large repeated blocks for VF1, VF2, and part of VF3. Registers mirror standard PCI/PCIe configuration concepts:

- PCI identity/config header fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, class codes, BARs, ROM BAR, interrupt line/pin.
- PCIe capability registers: `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`.
- PCIe extended capability/version/next-pointer fields: vendor-specific, AER, ARI, RTR.
- Interrupt capability fields: MSI/MSI-X message control, address/data, mask/pending, table/PBA offsets.
- AER fields: uncorrectable/correctable error status, masks, severities, header logs, TLP prefix logs.
- Link-generation fields: `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, including speed support, equalization status, de-emphasis, DRS, RTM presence.
- Reset timing fields: `RTR_DATA1` and `RTR_DATA2` for reset/DL-up/FLR/D3hot-to-D0 timing plus validity.

Dependencies are implicit rather than included in this chunk. These macros are intended to be consumed by AMDGPU/NBIO code that reads or writes registers using companion register-offset headers and shared bitfield helpers. The `*_SHIFT` and `*_MASK` pairs allow callers to compose or extract field values without hard-coding PCIe layout bits at call sites.

Integration role: this header is ABI- and hardware-description-relevant. It binds driver source to exact NBIO register layouts for a specific ASIC generation. Because VF0/VF1/VF2/VF3 blocks repeat the same PCIe capability schema with different macro prefixes, higher-level SR-IOV or virtual-function handling code can target a specific VF register block while using consistent field names.

Risks and gotchas:

- The chunk starts mid-definition and ends mid-definition, so file guards, includes, earlier VF0 context, and the remainder of VF3 are not visible.
- Macro names are long and mechanically generated; typo-level errors can silently target the wrong field if used manually.
- Masks use `L`-suffixed integer constants and include both 16-bit and 32-bit register fields. Callers must use the correct register width and shift/mask combination.
- Repeated VF blocks appear structurally identical; any divergence between VFs would be easy to miss in review.
- Some status/error bits may be write-one-to-clear or hardware-owned in actual PCIe semantics, but access behavior is not documented in this chunk.

Study notes: treat this file as generated hardware metadata, not business logic. To understand usage, search for these macro prefixes or specific fields such as `INITIATE_FLR_MASK`, `MSIX_EN_MASK`, `CPL_TIMEOUT_STATUS_MASK`, or `LINK_STATUS__CURRENT_LINK_SPEED_MASK` in AMDGPU NBIO/BIF code.
