## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`

Partial generated AMD NBIO 4.3.0 register-offset header. This chunk is almost entirely `#define` constants mapping NBIO/BIF/RCC/PCIe hardware register names to addresses or register indices; there is no executable logic.

Purpose: provide symbolic names for AMDGPU driver code that accesses PCIe/NBIO configuration, SR-IOV virtual-function config space, BIF mailbox/HDP/doorbell registers, RCC registers, MSI-X tables, PCIe link-control/status blocks, reset controls, and endpoint/root-complex PCIe capability registers.

Important symbols and patterns:
- `cfgBIF_CFG_DEV0_EPF0_VF12_0_*` through `VF15_0_*` define byte-addressed PCI config-space-like fields for VFs, with bases `0xfffe1030c000` through `0xfffe1030f000`. The chunk begins mid-`VF11_0`, so that block is incomplete here.
- VF config blocks repeat standard PCI fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, BARs, `PCIE_CAP`, `DEVICE_CAP`, `LINK_CNTL`, MSI/MSI-X, AER logs, TLP prefix logs, and ARI capability registers.
- `cfgBIF_BX_DEV0_EPF0_VF<N>_*` blocks cover VF0-VF15 MMIO/BIF-side registers. VF bases progress by `0x80000`, from `0xd0000000` to `0xd0780000`.
- Per-VF BIF symbols include BME/atomic error status, doorbell aperture base/control, HDP coherency flush/invalidate controls, GPU HDP flush request/done, transaction pending, address LUT bypass, and VM/HV mailbox buffers/control.
- `cfgRCC_DEV0_EPF0_VF<N>_*` blocks define RCC error/config/doorbell/IOV identifier registers and per-VF GFX MSI-X vectors. MSI-X vector registers are arranged as four 16-byte vector entries plus `GFXMSIX_PBA`.
- `regPCIEP_*`, `regPCIE_*`, `regPSWUSCFG0_*`, `regBIF_CFG_DEV0_RC_*`, and `regBIF_CFG_DEV0_EPF0_*` are register-index-style definitions paired with `_BASE_IDX 5`. These are distinct from the `cfg*` absolute-address constants.
- Several names intentionally alias the same numeric offset, reflecting subfields in the same DWORD or overlapping PCI config words: examples include `DEVICE_CNTL`/`DEVICE_STATUS`, `LINK_CNTL`/`LINK_STATUS`, MSI 32-bit versus 64-bit layouts, `IO_BASE_LIMIT`/`SECONDARY_STATUS`, and many lane equalization/margining control/status pairs.

Dependencies and integration role: this header is a low-level hardware map consumed by AMDGPU/NBIO code and register-access macros elsewhere. The `_BASE_IDX` constants likely select an MMIO base aperture used by AMD register helpers. Bit masks/shifts are not visible in this chunk and are probably defined in companion headers.

Risks:
- Do not treat all constants as the same address unit. `cfgBIF_*` values are full byte addresses, while `reg*` values are register indices/offsets for AMD register helpers.
- Overlapping defines are expected for PCI config subfields; deduplicating them mechanically could break call sites that rely on semantic names.
- Values exceed 32-bit signed range in the `0xfffe...` blocks; users must preserve unsigned/64-bit-safe handling where needed.
- This appears generated; manual edits risk desynchronizing from AMD’s register database.
- The provided chunk is partial at both ends, so surrounding include guards, comments, earlier VF blocks, and later definitions are unavailable.

Study notes: read this file as an ABI/hardware contract, not normal application code. The naming encodes hierarchy: block (`BIF`, `RCC`, `PCIE`), device/function/VF, then register. For SR-IOV work, compare the VF config-space blocks with the PF `regBIF_CFG_DEV0_EPF0_*` block to understand which PCIe capabilities are exposed per VF versus PF.
