## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`

This chunk is a partial view of an AMDGPU ASIC register bitfield header for NBIO 2.3. It consists entirely of C preprocessor `#define`s mapping PCIe/NBIO register fields to bit shifts and masks. The visible region starts mid-definition for `VF20`, fully covers repeated virtual-function blocks `VF21`, `VF22`, `VF23`, and ends inside the start of `VF24`.

Important symbols follow the generated naming pattern:

- `BIF_CFG_DEV0_EPF0_VF{N}_1_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF0_VF{N}_1_<REGISTER>__<FIELD>_MASK`

The covered registers describe PCI/PCIe configuration-space fields for virtual functions, including vendor/device IDs, command/status, class/revision, BARs, subsystem IDs, ROM base, capability pointers, PCIe device/link caps and controls, MSI/MSI-X, vendor-specific extended capabilities, AER status/mask/severity, header/TLP prefix logs, ATS, and ARI capability/control fields.

Dependencies are implicit: this header provides constants only and has no visible includes, functions, structs, or runtime logic in this chunk. Consumers are expected to combine these masks/shifts with MMIO or PCI config-space access helpers elsewhere in the AMD DRM driver.

Integration role: these macros are ABI/hardware-description data for register programming and decoding. They let driver code read, write, mask, and shift specific fields consistently across per-VF NBIO configuration blocks. The near-identical blocks for `VF21`, `VF22`, and `VF23` suggest hardware exposes repeated virtual-function register layouts.

Risks:

- The file is likely generated or vendor-derived; hand editing individual masks risks desynchronizing from hardware specs.
- Many masks use `L` suffix constants, so consumers should preserve expected integer widths when combining with 32-bit register values.
- Repetition across VF blocks increases copy/paste risk, but in generated headers it is also the expected structure.
- This chunk begins and ends mid-file, so include guards, surrounding register addresses, and complete `VF24` definitions are not visible here.

Study notes:

- For field extraction, use `(value & MASK) >> SHIFT`; for writes, clear with `~MASK` then OR shifted field value masked back into place.
- AER-related symbols are grouped as status, mask, and severity fields for uncorrectable/correctable PCIe errors.
- MSI-X table/PBA fields split BAR indicator bits (`BIR`) from aligned offsets.
- ATS and ARI capability/control macros expose virtualization/IOMMU-relevant PCIe features, important for SR-IOV-style paths.
