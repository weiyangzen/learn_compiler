## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`

This chunk is a generated AMDGPU NBIO 7.7.0 register-offset header. It contains preprocessor constants mapping PCIe/NBIO configuration-space register names to MMIO/register-address encodings, plus matching `_BASE_IDX` constants. The visible portion is entirely declarative: no functions, types, control flow, or runtime logic.

Important symbol patterns:

- `regBIF_CFG_DEV0_RC1_*`, `regBIF_CFG_DEV1_RC1_*`, `regBIF_CFG_DEV2_RC1_*`: root-complex PCIe config-space register offsets for devices 0-2.
- `regBIF_CFG_DEV0_EPF0_1_*`, `EPF1_1_*`, `EPF2_1_*`: endpoint-function config-space register offsets for device 0 functions 0-2.
- Every visible register has a paired `*_BASE_IDX` macro, consistently set to `5`.
- Address blocks are documented by comments, e.g. `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp` with base address `0xfffe00042000`, then a dense list of offsets.
- Multiple symbolic names intentionally alias the same address when PCI config dwords contain multiple fields, e.g. `VENDOR_ID` and `DEVICE_ID`, `COMMAND` and `STATUS`, `DEVICE_CNTL` and `DEVICE_STATUS`, lane status/control pairs, MSI data variants, SR-IOV fields.

Covered register areas include standard PCI/PCIe configuration fields, capabilities, MSI/MSI-X, AER error reporting, virtual channel resources, lane equalization, ACS, ATS, PASID, Page Request Interface, SR-IOV, VF resizable BARs, Data Link Feature, 16GT PHY/link registers, PCIe lane margining, power budget/DPA, and AMD GPU IOV vendor-specific registers. `EPF2_1` additionally shows SATA-oriented registers such as `SBRN`, `FLADJ`, `SATA_CAP_*`, and `SATA_IDP_*`.

Dependencies are implicit C preprocessor usage only. Consumers elsewhere in the AMDGPU driver likely include this header to use stable symbolic names with register access macros. This file depends on naming conventions matching companion headers for bitfields/masks, but no such companion file is visible in this chunk.

Integration role: this header is ABI/binary-tooling-relevant in the sense that the numeric constants encode hardware register addresses for a specific ASIC block version. Driver register reads/writes against these constants must match the silicon register map exactly; incorrect values would affect PCIe setup, error handling, virtualization, power, or link-training behavior.

Risks and cautions:

- The chunk begins mid-file and ends truncated at `#define regBIF`, so surrounding include guards, license text, earlier blocks, and later definitions are not visible.
- Many macros share the same address by design; tooling that assumes one symbol per address would report false duplicates.
- Values are large hex constants, so code using narrower integer types could truncate addresses if not handled by existing register-access infrastructure.
- Manual edits are high risk. The regular spacing, naming, and repeating offset patterns indicate generated hardware-header content.

Study notes: read this as a register map, not hand-authored driver logic. The most useful structure is the address-block comment followed by a family of `reg...` and `reg..._BASE_IDX` macros. Compare device/function prefixes and offset deltas to understand how repeated PCIe config spaces are laid out across RC devices and endpoint functions.
