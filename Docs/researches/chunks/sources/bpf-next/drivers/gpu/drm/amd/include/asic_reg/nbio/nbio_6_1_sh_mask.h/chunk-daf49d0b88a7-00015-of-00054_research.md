## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`

This chunk is a generated-style AMD GPU NBIO 6.1 register bitfield mask header. It defines `#define` constants for PCIe/BIF configuration register fields, mostly as paired `__SHIFT` and `_MASK` macros. The visible slice starts mid-definition for VF11, fully covers VF12-VF14, and begins VF15 before truncating.

Important visible symbol families:

- `BIF_CFG_DEV0_EPF0_VF11_1_*`: tail of VF11 PCIe AER, ATS, and ARI field definitions.
- `BIF_CFG_DEV0_EPF0_VF12_1_*`, `VF13_1_*`, `VF14_1_*`, partial `VF15_1_*`: repeated virtual-function PCI config layouts.
- Standard PCI config fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, class/subclass/prog-if, BARs `BASE_ADDR_1..6`, subsystem IDs, ROM BAR, capability pointer, interrupt line/pin.
- PCIe capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, plus PCIe 2 fields like `DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`.
- Interrupt capabilities: `MSI_*` and `MSIX_*`, including MSI address/data/mask/pending and MSI-X table/PBA BIR+offset fields.
- Advanced/Error features: `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, uncorrectable/correctable error status, mask, severity, AER control, TLP header logs, TLP prefix logs.
- Translation/routing extensions: `PCIE_ATS_*` and `PCIE_ARI_*`.

Dependencies are implicit: this header exposes raw preprocessor constants only. Consumers elsewhere in the AMD DRM driver likely combine these masks/shifts with register address definitions from companion `*_d.h`/offset headers and register access helpers. The chunk itself has no functions, types, includes, or executable logic.

Integration role: these constants are ABI-adjacent hardware interface definitions for NBIO/BIF PCIe config space on AMD ASICs. Driver code can use them to extract or set fields without hard-coded bit positions, for example `(value & FIELD_MASK) >> FIELD_SHIFT`, or to compose writes while preserving unrelated bits.

Risks:

- This is highly repetitive generated data; hand edits are risky because VF12/VF13/VF14 layouts are nearly identical and a one-bit drift would silently misprogram hardware.
- Names such as `...ERR_MASK__DLP_ERR_MASK_MASK` are awkward but intentional from the register/field naming scheme; downstream code may depend on exact macro names.
- The visible chunk begins and ends mid-file, so malformed-looking boundary text should be treated as chunk truncation, not necessarily a source error.
- `0xFFFFFFFFL` and other `L`-suffixed masks assume compatible integer width/sign behavior in consumers; use unsigned-aware operations when composing values.
- Reserved fields like `DEVICE_STATUS2__RESERVED_MASK`, `SLOT_CAP2__RESERVED_MASK`, etc. should not be written casually.

Study notes: this file does not give register addresses, only bit layout. To understand a complete access path, pair these macros with the corresponding NBIO register offset header and the AMDGPU register read/write helper using the same `BIF_CFG_DEV0_EPF0_VF*_1_*` register names.
