## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO register bitfield header. It defines `__SHIFT` and `_MASK` macros for PCI/PCIe configuration-space fields under NBIF/BIF address blocks, mainly for `DEV2_EPF3`, `DEV2_EPF4`, and the beginning of `DEV2_EPF5`, plus the tail of `DEV0_EPF4`.

Important symbol patterns:
- `BIF_CFG_DEV*_EPF*_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV*_EPF*_<REGISTER>__<FIELD>_MASK`
- Address-block comments such as `nbio_nbif0_bif_cfg_dev2_epf3_bifcfgdecp` group repeated PCIe endpoint-function register layouts.

Covered register groups include standard PCI config identity/control fields (`VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision/header/BIST, BARs, subsystem IDs, interrupt fields), PCI power management (`PMI_CAP`, `PMI_STATUS_CNTL`), PCIe capabilities (`PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `LINK_CAP`, `LINK_CNTL`, `DEVICE_CAP2`, `LINK_CAP2`, etc.), MSI/MSI-X tables, SATA capability/index/data fields, vendor-specific enhanced capabilities, AER error status/mask/severity/header logs, BAR enhanced capabilities, power budgeting, DPA, ACS, PASID, ARI, and RTR timing data.

Dependencies are implicit: this header provides constants consumed by AMDGPU register access code elsewhere. It contains no functions, types, includes, or compile-time logic in the visible chunk. The masks assume callers perform the usual read/modify/write pattern and pair each mask with its matching shift when extracting or composing register fields.

Integration role: this is low-level ABI/binary-tooling-relevant hardware description. Driver code can use these macros to address individual PCIe capability bits without embedding numeric constants. The repeated `DEV2_EPF3`, `DEV2_EPF4`, and `DEV2_EPF5` prefixes indicate per-device/per-endpoint-function copies of mostly identical PCIe config layouts.

Risks:
- The chunk is mechanically repetitive; copy-generation mistakes would be hard to notice manually.
- Similar names differ only by device/function prefix, so accidental use of an `EPF3` macro for `EPF4` code could compile but target the wrong hardware field.
- Some field names include doubled suffixes such as `..._MASK_MASK`, reflecting fields whose semantic name is already `*_MASK`; this is expected but easy to misuse.
- Several masks use `L`-suffixed constants, including `0xFFFFFFFFL`; consumers should avoid signedness surprises when combining with narrower or signed types.
- The provided chunk ends mid-line at `#d`, so the visible `DEV2_EPF5_LINK_CAP` block is incomplete.

Study notes: treat this file as generated register metadata, not handwritten logic. When auditing driver behavior, search for these macro names in implementation files to see which capabilities are actually read or written, especially AER, ACS, PASID/ARI, BAR sizing, MSI/MSI-X, and FLR/RTR timing fields.
