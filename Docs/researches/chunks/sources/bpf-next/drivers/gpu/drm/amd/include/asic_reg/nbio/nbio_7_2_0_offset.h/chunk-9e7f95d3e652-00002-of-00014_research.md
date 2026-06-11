## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`

Partial chunk of an AMD GPU NBIO 7.2.0 register-offset header. It contains only preprocessor constants, mapping symbolic register names to offsets and, for MMIO-style registers, companion `_BASE_IDX` selector values. No functions, structs, or executable logic are visible.

**Purpose:** provide generated/SoC-specific symbolic offsets for NBIO, BIF, RCC, GDC, PCIe config-space, MSI/MSI-X, doorbell, reset, RAS, strap, and address-remap registers. Driver code can include this header to avoid hard-coded numeric register addresses.

**Important symbols/configuration:**
- `cfgBIFPLR1_*` through `cfgBIFPLR6_*`: repeated PCIe root/bridge configuration-space layouts with standard PCI config fields and extended capabilities.
- PCIe capability groups include MSI, SSID, vendor-specific, VC, AER, ACS, multicast, L1 PM substate, DPC, ESM, DLF, 16GT PHY, margining, and CCIX-related registers.
- `regBIF_BX_PF0_*`, `regBIF_BX0_*`: indirect MMIO/index/data registers, BIOS scratch registers, interrupt controls, CAM remap registers, doorbell controls, HDP coherency flush controls, pending-transaction status, and address LUT entries.
- `regRCC_*`: RCC strap, endpoint/downstream PCIe controls, GPUIOV/host VM controls, peer FB offsets, requester ID restore, and function-related configuration.
- `regRCC_DEV0_EPF0_0_GFXMSIX_*`: MSI-X vector table offsets for vectors 0-3 plus PBA, with repeated aliases sharing the same offset.
- `regGDC0_*`, `regGDCSOC_*`, `regGDCSHUB_*`, `regGDCNIC_*`, `regSHUB_*`: GDC/SHUB/NIC clock, doorbell, RAS, and reset-related registers at high absolute-looking offsets such as `0x4f5c00`.
- `regBIF_CFG_DEV0_RC0_*`: root-complex PCI config register aliases using dword-oriented offsets and `_BASE_IDX 5`.

**Dependencies:** this header depends on C preprocessing only. The visible chunk implies consumers must know how to combine register offset constants with `_BASE_IDX` values and the AMDGPU register access helpers defined elsewhere. No bit masks or field shifts are included in this chunk.

**Integration role:** this is ABI/binary-tooling-relevant hardware description data. These constants are likely consumed by low-level AMD DRM code for MMIO reads/writes, indirect register access, PCIe configuration handling, reset sequencing, interrupt setup, doorbell setup, RAS handling, and virtualization/I/O remapping paths.

**Risks:**
- Many symbols intentionally alias the same offset, e.g. MSI address/data overlap and MSI-X `_1`/`_2` variants. Consumers must rely on field masks from other headers to avoid corrupting adjacent fields.
- Offsets mix byte-style PCI config offsets (`cfgBIFPLR*`) with register-index style offsets (`reg*`) and high absolute offsets; using the wrong accessor or base index would address the wrong register.
- The chunk starts mid-line (`T 0x00a0`), so the immediately preceding symbol is unavailable.
- Repeated BIFPLR blocks are nearly identical; copy/paste or generated-header drift could be hard to notice without tooling.

**Study notes:** treat this file as generated register metadata, not hand-written logic. When studying consumers, track each symbol’s prefix: `cfgBIFPLR*` for PCI config-space-style offsets, `regBIF_*` for BIF/NBIO registers, `regRCC_*` for RCC/PCIe control and virtualization registers, and `regGDC*/regSHUB*` for GDC/RAS/reset domains. The companion `_BASE_IDX` constants are as important as the raw offsets for register access.
