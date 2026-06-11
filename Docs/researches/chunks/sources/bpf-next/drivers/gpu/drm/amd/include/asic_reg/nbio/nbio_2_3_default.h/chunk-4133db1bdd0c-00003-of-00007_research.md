## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`

Partial generated-style C header containing preprocessor constants for AMD NBIO 2.3 register reset/default values. This chunk is data-only: no functions, types, includes, conditionals, or executable logic are visible. The symbols are `#define` macros ending in `_DEFAULT`, intended to supply literal 32-bit register defaults to other AMDGPU/NBIO code.

Important visible groups:

- `smnBIF_CFG_DEV0_EPF0_VF24_*` through `smnBIF_CFG_DEV0_EPF0_VF30_*`: repeated PCI configuration-space defaults for virtual functions. Most fields default to `0x00000000`, with notable repeated values such as `ADAPTER_ID_DEFAULT 0x73101002`, `CAP_PTR_DEFAULT 0x00000048`, `PCIE_CAP_LIST_DEFAULT 0x0000a000`, `PCIE_CAP_DEFAULT 0x00000002`, `LINK_CAP_DEFAULT 0x00000d04`, `DEVICE_CAP2_DEFAULT 0x00010000`, `LINK_CAP2_DEFAULT 0x0000001e`, `MSI_MSG_CNTL_DEFAULT 0x00000082`, AER list `0x20020000`, and ATS enhanced capability list `0x2c000000`.
- `smnPCIEMSIX_VECT0_*` through `smnPCIEMSIX_VECT255_*`: MSI-X table defaults for 256 vectors, with each vector exposing `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL`, all defaulting to zero in this chunk.
- `smnPCIEMSIX_PBA_0_DEFAULT` through `_PBA_7_DEFAULT`: MSI-X pending bit array defaults, all zero.
- `smnPCIEP_*`, `smnPCIE_TX_*`, `smnPCIE_RX_*`, `smnPCIE_LC_*`, `smnPSWUSP0_*`: PCIe port/link-control defaults. These include nonzero link-training, flow-control, replay, reset, clock/power, and lane-control values such as `smnPCIEP_PORT_CNTL_DEFAULT 0x06000009`, `smnPCIE_LC_TRAINING_CNTL_DEFAULT 0x94009880`, `smnPCIE_LC_LINK_WIDTH_CNTL_DEFAULT 0xda800006`, and `smnPCIE_LC_CNTL9_DEFAULT 0xf0ffec00`.
- `cfgBIF_CFG_DEV0_SWDS0_*`: downstream switch/bridge PCI config defaults. Visible values identify AMD vendor ID `0x00001002`, bridge class/subclass defaults `BASE_CLASS 0x6`, `SUB_CLASS 0x4`, PCIe capability defaults, AER masks/severity, lane equalization defaults, ACS/DLF/16GT/margining enhanced capability lists, and per-lane margining/equalization defaults.
- `cfgBIF_CFG_DEV0_EPF0_VF0_0_*` through visible start of `VF10_0`: another namespace for VF configuration defaults, structurally matching the earlier `smnBIF_CFG_DEV0_EPF0_VF*` blocks.

Dependencies are entirely preprocessor-level. The visible chunk does not depend on C library headers or kernel APIs, but consumers must know the corresponding register addresses and field meanings from companion ASIC register headers or generated metadata.

Integration role: this header is a hardware register-default catalog for AMDGPU/NBIO code. It likely supports register programming, reset validation, debug dumps, or generated register tables where code needs the documented default value for PCIe, SR-IOV VF config, MSI/MSI-X, AER, ATS, and link-control registers.

Risks and study notes:

- The file is highly repetitive and likely generated; manual edits are risky because a single wrong literal or VF index can silently change hardware behavior.
- There are two visible naming prefixes, `smn` and `cfg`, for similar VF config concepts. Consumers must use the namespace that matches their register-access path.
- Many zero defaults are meaningful hardware defaults, not absence of data.
- Chunk boundaries matter: this starts mid-`VF23` data and ends mid-`VF10_0`, so full VF coverage and header guards cannot be verified from this excerpt.
- ABI/binary-tooling relevance is high because these constants encode PCIe-visible configuration defaults and interrupt-table state used by low-level driver/hardware interactions.
