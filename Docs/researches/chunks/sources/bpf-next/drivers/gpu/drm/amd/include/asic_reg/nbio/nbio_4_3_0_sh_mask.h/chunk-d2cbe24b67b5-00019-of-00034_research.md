## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_sh_mask.h`

This chunk is a register bitfield mask/shift header for AMD GPU NBIO 4.3.0 PCIe/BIF configuration space. It is purely preprocessor data: no functions, types, storage, or runtime logic are visible. The chunk starts mid-`VF10`, fully covers `VF11`, `VF12`, and most of `VF13`, then begins `VF14` before truncating.

Important symbols are grouped by virtual function address blocks such as `nbio_nbif0_bif_cfg_dev0_epf0_vf11_bifcfgdecp`. Each register field is represented by paired macros:

- `...__FIELD__SHIFT`: bit offset within the register.
- `...__FIELD_MASK`: bit mask for extracting or setting the field.

Visible register groups model PCI/PCIe config-space capabilities for SR-IOV virtual functions: vendor/device IDs, command/status, class/revision, BARs, ROM base, capability pointers, PCIe capability/device/link control and status, MSI/MSI-X, vendor-specific extended capabilities, Advanced Error Reporting, header/TLP prefix logs, and ARI capability/control.

Dependencies are implicit C preprocessor consumers in AMDGPU/NBIO code. The macros use integer literals with `L` suffix and assume conventional bitfield helpers elsewhere will combine masks and shifts. This file likely pairs with an address header that supplies register offsets; this chunk only defines field layout.

Integration role: driver code can use these definitions to program or inspect PCIe virtual function configuration registers without hardcoding bit positions. The repeated `VF11`, `VF12`, `VF13`, and `VF14` naming suggests mechanically generated per-VF aliases for identical register layouts.

Risks and gotchas:

- The file is highly repetitive and likely generated; manual edits risk inconsistent masks/shifts across VFs.
- Several masks are full-width `0xFFFFFFFFL`; consumers must use appropriately sized integer types.
- Some macros contain duplicated words by convention, e.g. `...ERR_MASK__DLP_ERR_MASK_MASK`, which is awkward but meaningful: register name plus field mask suffix.
- This is a partial view, so include guards, provenance comments, address macros, and consumers are not visible.
- Bitfield correctness is ABI/hardware-contract critical; even one wrong shift or mask can misprogram PCIe capabilities or error handling.

Study notes: read these definitions as data tables for PCIe config-space layouts. Compare repeated VF blocks when validating generation consistency, and cross-reference register offsets from the companion ASIC register address header before using any symbol.
