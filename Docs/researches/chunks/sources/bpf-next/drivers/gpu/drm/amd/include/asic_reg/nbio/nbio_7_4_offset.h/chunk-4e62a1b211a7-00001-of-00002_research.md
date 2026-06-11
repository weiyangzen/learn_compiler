## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_offset.h`

**Purpose:** Hardware register offset header for AMD NBIO 7.4 PCIe/NBIF configuration spaces. The visible chunk is a generated-style list of `#define` constants mapping symbolic register names to byte offsets within several PCI configuration address blocks.

**Important symbols/configuration:**  
The file has an include guard `_nbio_7_4_OFFSET_HEADER` and no visible includes. It defines offsets for address blocks with base address `0x0`, including `cfgPSWUSCFG0_*`, physical endpoint/function blocks `cfgBIF_CFG_DEV0_EPF0_0_*` and `cfgBIF_CFG_DEV0_EPF1_0_*`, switch/downstream block `cfgBIF_CFG_DEV0_SWDS0_*`, and virtual-function blocks `cfgBIF_CFG_DEV0_EPF0_VF0_0_*` through part of `VF15`. Covered register groups include standard PCI IDs/status/command, BARs, MSI/MSI-X, PCIe capabilities, AER, ACS/ATS/PASID/ARI/SR-IOV, 16GT PHY/link controls, lane equalization/margining, resize BAR, and AMD GPU IOV vendor-specific mailbox/framebuffer/scheduler registers.

**Dependencies:**  
This is pure preprocessor data: no types, functions, or direct source dependencies are visible. Consumers must supply the actual register access mechanism, address block selection, width handling, and bitfield definitions.

**Integration role:**  
These constants likely serve as ABI-sensitive hardware offsets for AMDGPU/NBIO code paths that read or write PCIe/NBIF configuration registers. The macro names encode the functional block and register identity, while the numeric value encodes the offset used by low-level MMIO/config-space helpers.

**Risks:**  
Offsets are untyped and do not encode register width, access permissions, or side effects. Several aliases intentionally share offsets, such as MSI 32-bit/64-bit layouts (`MSI_MSG_ADDR_HI` and `MSI_MSG_DATA` at `0x00a8`, `MSI_MASK_64` and `MSI_PENDING` at `0x00b0`), which can be misused if the active capability format is not known. The file is macro-heavy and globally named, so collisions or stale generated data would be hard to detect at compile time. The provided chunk ends mid-file after a bare `#`, so the closing include guard and remaining VF15+ content are not visible here.

**Study notes:**  
Read this as a hardware map, not executable logic. The repeated VF blocks are structurally similar and useful for comparing physical-function versus virtual-function exposure: VFs show a smaller capability set than PFs and omit many PF-only controls. For debugging register access, verify the selected address block first, then match the symbolic offset and expected access width before interpreting any value.
