## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`

This chunk is a generated-style AMDGPU NBIO 2.3 register-default header. It defines C preprocessor constants for default reset/configuration values of PCIe/BIF/NBIO register blocks, mostly for SR-IOV virtual functions. There is no executable logic in the visible range, only `#define` symbols and `// addressBlock:` comments grouping them by hardware register block.

Important visible symbol families:

- `cfgBIF_CFG_DEV0_EPF0_VF10_0_*_DEFAULT` through `cfgBIF_CFG_DEV0_EPF0_VF30_0_*_DEFAULT`: PCI configuration-space defaults for VFs 10-30.
- `mmBIF_BX_DEV0_EPF0_VF0_*_DEFAULT` through at least `VF23`: memory-mapped BIF defaults for per-VF blocks.
- `mmRCC_DEV0_EPF0_VF*_RCC_*_DEFAULT`: RCC-related per-VF defaults.
- `mmRCC_DEV0_EPF0_VF*_GFXMSIX_*_DEFAULT`: per-VF GFX MSI-X vector defaults.

Recurring PCIe defaults include `CAP_PTR_DEFAULT 0x00000048`, `PCIE_CAP_LIST_DEFAULT 0x0000a000`, `PCIE_CAP_DEFAULT 0x00000002`, `LINK_CAP_DEFAULT 0x00000d04`, `DEVICE_CAP2_DEFAULT 0x00010000`, `LINK_CAP2_DEFAULT 0x0000001e`, `MSI_MSG_CNTL_DEFAULT 0x00000082`, vendor-specific enhanced cap list `0x11000000`, AER enhanced cap list `0x20020000`, and ATS enhanced cap list `0x2c000000`. Most other PCI config fields default to zero. `ADAPTER_ID_DEFAULT` is consistently `0x73101002` for the visible VF config blocks.

The BIF/RCC per-VF blocks expose operational defaults for indirect MMIO access, doorbell apertures, HDP coherency flush controls, transaction-pending status, mailbox buffers/control/interrupts, and MSI-X vectors. Notable nonzero defaults are `DOORBELL_SELFRING_GPA_APER_CNTL_DEFAULT 0x00000100` and each `GFXMSIX_VECT{0..3}_CONTROL_DEFAULT 0x00000001`; most address/data/status/mailbox fields are zero.

Dependencies are purely textual/preprocessor-level: consumers include this header to obtain named hardware reset values. The chunk itself includes no headers and declares no types, functions, enums, or data objects. Its integration role is ABI/hardware-description support for AMDGPU NBIO register programming, validation, or initialization code elsewhere in the driver tree.

Risks and maintenance notes:

- The file is highly repetitive and likely generated from hardware register metadata; manual edits risk introducing one-off VF inconsistencies.
- Macro names encode hardware topology (`DEV0_EPF0_VF*`, `BIF`, `RCC`, `SYSPFVFDEC`, `BIFPFVFDEC1`, `BIFDEC2`), so renames are ABI-like within the driver source even though they are preprocessor symbols.
- The visible chunk starts mid-definition and ends mid-line at `#define mmBIF_BX_DEV...`, so completeness cannot be assessed from this excerpt.
- Many VFs share identical defaults; downstream code should avoid assuming semantic differences among VFs unless defined in unavailable portions or other register headers.
- Values such as PCIe capability lists, MSI/MSI-X defaults, ATS/AER capability pointers, and doorbell aperture control are hardware-sensitive; incorrect constants could affect SR-IOV enumeration, interrupt setup, or VF isolation behavior.
