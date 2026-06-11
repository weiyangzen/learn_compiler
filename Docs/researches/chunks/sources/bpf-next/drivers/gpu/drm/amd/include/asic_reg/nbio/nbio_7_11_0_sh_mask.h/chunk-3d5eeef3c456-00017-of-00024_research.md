## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_sh_mask.h`

This chunk is a generated AMDGPU/NBIO register bitfield mask header. It defines C preprocessor constants for register field shifts and masks, mainly for PCI/PCIe configuration-space style registers in NBIO 7.11.0. There is no executable logic here; consumers use these macros to extract, test, or compose fields in MMIO/config register values.

Important visible symbol groups:

- `BIF_CFG_DEV1_EPF1_0_*`: endpoint function 1 configuration fields.
  - PCI identity/header fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, class-code bytes, BARs, subsystem IDs, ROM base, interrupt line/pin.
  - Power management: `PMI_CAP_LIST`, `PMI_CAP`, `PMI_STATUS_CNTL`.
  - PCIe capability: `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, plus `DEVICE_CAP2/CNTL2/STATUS2`, `LINK_CAP2/CNTL2/STATUS2`.
  - MSI/MSI-X: `MSI_*`, `MSIX_*` masks for message control, addresses, data, masks, pending bits, table/PBA location.
  - SATA capability and IDP index/data fields.
  - Extended capabilities: vendor-specific, AER, resizable BAR, power budget, DPA, ACS, PASID, ARI, SR-IOV, VF resizable BAR, and RTR timing.
- `BIF_CFG_DEV2_RC0_*`: root complex / root port configuration fields.
  - PCI bridge header fields: bus numbering, IO/memory/prefetchable windows, bridge control, secondary status.
  - PCIe root/slot fields: slot capability/control/status, root control/cap/status, root AER command/status/source ID.
  - VC, device serial number, ACS, DLF, 16GT PHY/equalization, lane error/status, and per-lane equalization fields.
- The chunk starts mid-definition around `BIF_CFG_DEV1_EPF0_0_LANE_15_MARGINING_*` and ends mid-definition at `BIF_CFG_DEV2_RC0_LANE_6_EQUALIZATION_CNTL_16GT...`, so this is only a partial view.

Dependencies are implicit: these macros are intended for driver code that already knows the register addresses, read/write accessors, and field-helper conventions. This file supplies only `_SHIFT` and `_MASK` constants; it does not define register offsets, types, access methods, or helper functions.

Integration role: this header is ABI/binary-tooling relevant because it encodes hardware register layout. The macro names preserve ASIC block, device/function, register, and field identity, allowing generated or hand-written AMDGPU code to manipulate PCIe/NBIO configuration registers without hard-coded bit numbers.

Risks and gotchas:

- Mask/shift correctness is critical; a wrong constant can silently program the wrong hardware bit.
- Many fields are repeated across endpoint/root-complex variants with similar names but different semantics, e.g. endpoint `INITIATE_FLR` vs root-complex `BRIDGE_CFG_RETRY_EN` sharing bit 15 in `DEVICE_CNTL`.
- Some names intentionally contain doubled suffixes such as `*_MASK_MASK` because the field name itself is `*_MASK`; this is awkward but consistent with generated register headers.
- Constants use `L`-suffixed literals. Callers should use appropriately sized unsigned storage when shifting or composing 32-bit register values.
- Reserved fields are exposed as masks in places like `DEVICE_STATUS2`, `SLOT_CAP2`, and `LINK_CAP_16GT`; callers should avoid treating them as stable control bits.

Study notes: read this as a register map, not as normal C logic. The pattern is always `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`. For extraction, apply the mask then shift down; for insertion, shift the field value up then mask. Compare endpoint (`EPF`) and root-complex (`RC`) sections carefully, because the same PCIe capability concepts recur with role-specific fields.
