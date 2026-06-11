# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h/chunk-170d74eaeb68-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h/chunk-170d74eaeb68-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h/chunk-170d74eaeb68-00003-of-00004_research.md` |
| 4 | 786432-861000 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h/chunk-170d74eaeb68-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-170d74eaeb68-00001-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h`

This chunk is an AMDGPU hardware register offset header for NBIO 7.9.0. It contains preprocessor constants mapping named NBIO/BIF/RCC/GDC/PCIe configuration registers to numeric offsets plus companion `_BASE_IDX` constants identifying the register aperture/base index. It is data-only C header content: no functions, structs, inline logic, or includes are visible.

Important symbol groups visible:

- `regBIF_BX0_*`: BIF/BX system decode registers, including PCIe indirect index/data registers, BIOS/SBIOS/driver/firmware scratch registers, interrupt controls, MMIO CAM remap entries, doorbell controls, HDP coherency flush controls, mailbox registers, BACO/power/reset controls, and NBIF GFX address LUTs.
- `regRCC_*`: RCC/downstream/endpoint/device register blocks for PCIe control, straps, errors, RX/TX control, requester ID, link speed, reset, GPUIOV, HostVM, peer ranges, bus numbering, and peer framebuffer offsets.
- `regRCC_DEV0_EPF0_GFXMSIX_*`: MSI-X vector table and pending-bit-array offsets for endpoint function 0.
- `regGDC0_*`: GDC decode offsets for A2S/S2A control, tag allocation, clock/power gating, doorbell status, and related miscellaneous control.
- `cfgBIF_CFG_DEV0_EPF0_*` / `cfgBIF_CFG_DEV0_EPF1_*`: byte-oriented PCI configuration-space offsets for endpoint functions, including standard PCI header fields, PM capability, PCIe capability, MSI/MSI-X, AER, BAR enhanced capability, DPA, ACS, ATS, PASID, SR-IOV, 16GT/32GT link capability, margining, and vendor-specific GPUIOV capability space.
- `regBIF_CFG_DEV0_RC0_*` and `regBIF_CFG_DEV0_EPF0_0_*`: register-style views of PCI configuration space using dword-style offsets and `_BASE_IDX 8`, with many fields sharing offsets because they occupy different bitfields within the same dword.

Dependencies are implicit rather than textual. Consumers are expected to include this header from AMDGPU/NBIO code and combine these macros with register access helpers that understand `_BASE_IDX` and the ASIC register aperture layout. This file likely pairs with separate mask/shift headers for bitfield definitions; none are visible in this chunk.

Integration role: this header is a hardware ABI map between driver code and NBIO 7.9.0 silicon registers. Correct offsets are required for PCIe setup, interrupts, reset/power management, SR-IOV/GPUIOV virtualization, mailbox communication, BAR handling, and link diagnostics. The constants are compile-time interface points used by low-level driver paths rather than runtime configuration.

Risks and caveats:

- Many symbolic names intentionally alias the same numeric offset, reflecting packed PCI config fields or multi-field registers. Consumers must use correct masks/shifts elsewhere; offset equality alone does not imply interchangeable semantics.
- Offset units vary by naming/context: `cfg*` entries appear byte-addressed PCI config offsets, while many `reg*` config views are dword-indexed offsets. Mixing access helpers could address the wrong hardware location.
- `_BASE_IDX` values differ by block (`0`, `1`, `2`, `3`, `4`, `8`) and are part of the address calculation contract.
- The chunk ends mid-definition at `#define`, so the file is incomplete here; do not assume the final register list, closing include guard, or later blocks from this view.
- As generated register-map style code, manual edits are high risk unless synchronized with the authoritative hardware register database.

Study notes: read this as a lookup table, not business logic. Start by grouping symbols by `addressBlock` comments, then track which access path a consumer uses: direct MMIO-like `regBIF_*`, PCI config `cfgBIF_*`, or register-indexed config `regBIF_CFG_*`. Pay special attention to virtualization-related ranges (`SRIOV`, `GPUIOV`, `VF*_FB`, mailbox, partition capability/status) and PCIe link-management ranges (`16GT`, `32GT`, equalization, margining), since those are dense and easy to misuse.

### Chunk 2: `chunk-170d74eaeb68-00002-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h`

This chunk is a generated AMDGPU NBIO 7.9.0 register-offset header. It defines C preprocessor constants mapping symbolic register names to numeric offsets, plus matching `_BASE_IDX` macros. The visible section is data-only: no functions, types, includes, masks, or bitfield definitions appear here.

Important symbols are grouped by `addressBlock` comments and hardware domains:

- `regBIF_CFG_DEV0_EPF0_0_PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*`: GPU IOV vendor-specific PCIe header offsets, including GFX scheduler DWORDs and interrupt enable/status registers.
- `regBIF_CFG_DEV0_EPF1_0_*`: PCI configuration-space style registers for device 0 endpoint function 1, including vendor/device IDs, BARs, MSI/MSI-X, PCIe capabilities, AER, ACS, PASID, ARI, DPA, and power-budget capabilities.
- `regRCC_*`: RCC/root-complex-control style PCIe port, endpoint, downstream, and PFC registers.
- `regPCIEMSIX_VECT0_*` through `regPCIEMSIX_VECT255_*`: MSI-X table entries. Each vector uses four consecutive registers: `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL`.
- `regPCIEMSIX_PBA_0` through `_7`: MSI-X pending-bit-array registers.
- `regSUM_INDEX`, `regSUM_DATA`, `regSUM_INDEX_HI`: indexed access registers for a SUM block.
- `regRCC_STRAP*` / `regRCC_DEV*_EPF*_STRAP*`: strap/configuration registers for ports and endpoint functions.
- `regHARD_RST_CTRL`, `regSELF_SOFT_RST`, `regBIF_PF_FLR_*`, `regBIF_*_INTR_*`: reset, FLR, D-state, and interrupt-status/mask offsets.
- `regDOORBELL0_CTRL_ENTRY_*` and `regAID*_VF*_BASE_ADDR`: doorbell and virtual-function base-address configuration in the BIF misc block.

All visible `_BASE_IDX` values are `8`, so consumers likely pair these offsets with an AMD register-access macro/table that selects register aperture/base index 8. Offsets appear to be register indices rather than byte offsets, consistent with AMD generated `asic_reg` headers, but this chunk itself does not define the conversion.

Dependencies are implicit: this header depends on downstream AMDGPU code using these macro names with register read/write helpers. It also likely pairs with separate mask/shift headers for bitfields, since this file only provides register offsets.

Integration role: this file is a hardware ABI map for NBIO/BIF/PCIe-related driver code. It lets C code refer to stable symbolic names instead of embedding numeric offsets when configuring PCIe capabilities, MSI-X state, resets, virtual functions, straps, doorbells, and GPU IOV state.

Risks and gotchas:

- Several symbolic names intentionally share the same offset, reflecting fields packed into one DWORD, e.g. `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, DPA substate allocations, and MSI 32/64-bit variants. Treating each macro as an independent full register can cause incorrect writes.
- Reset, FLR, interrupt-mask/status, strap, doorbell, VF base-address, and MSI-X table registers are hardware-sensitive; writes need exact sequencing from code outside this chunk.
- The chunk begins and ends mid-file, so header guards, includes, surrounding generated metadata, and later macros are not visible.
- The dense MSI-X vector sequence is easy to misuse manually; vector math must preserve the four-register stride.

### Chunk 3: `chunk-170d74eaeb68-00003-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h`

This chunk is a generated-style AMD NBIO 7.9.0 register offset header. It contains preprocessor constants only: `reg...` symbols for MMIO/SMN-style registers, paired `reg..._BASE_IDX` selectors, and `cfg...` symbols for PCI configuration-space offsets. There are no functions, structs, includes, or executable logic visible.

Important symbol groups visible here include NBIF/BIFC controls, doorbell access controls for PF/VF, PCIe RCC endpoint/downstream/device blocks, `BIF_BX1` scratch/CAM/doorbell/mailbox/VF controls, GDC/SION doorbell and reset registers, IO hub/NB misc configuration, RAS/parity/poison/action-control registers, device steering and RC bridge indirect config registers, IOMMU L2/L2 index controls, and PCI config layouts for root complex plus `EPF0_VF0` through `EPF0_VF7`. The address block comments document decoded hardware blocks and base addresses such as `0x10120000`, `0x1400000`, `0x13b10000`, and `0x15700000`, while the macros provide the actual offsets used by code.

Dependencies are implicit: driver code including this header must combine these constants with AMDGPU register access helpers and the matching bitfield/mask headers. The `_BASE_IDX` values vary by block (`8`, `5`, `2`, `0`), so callers need to use the correct register-access path for each address space. The `cfg...` PCI config constants do not have `_BASE_IDX` companions in the visible portion and represent config offsets such as vendor/device IDs, BARs, MSI/MSI-X, AER, ATS, ARI, lane equalization, and PCIe link capability/control/status fields.

Integration role is hardware binding: this file names stable offsets for NBIO/BIF/RCC/GDC/IOMMU/RAS access in the AMD DRM driver. It is ABI/binary-tooling relevant because these constants map directly to ASIC register layouts and PCI configuration space; incorrect values can cause wrong MMIO reads/writes, failed virtualization setup, broken doorbells, bad reset/power behavior, or unreliable error reporting.

Risks and quirks visible in the chunk: the first and last lines are cut by chunk boundaries, so this is not a complete parseable view. Several symbols intentionally alias the same numeric offset, for example DPA substate/power allocation fields and MSI data/mask/pending variants. That is normal for register overlays but risky for naive duplicate-offset audits. The file is macro-only and has no type safety, width metadata, access permissions, or field masks in this chunk. Manual edits would be high risk; values should be regenerated or checked against the ASIC register source.

Study notes: distinguish `reg` hardware register offsets from `cfg` PCI config offsets. Track address block comments alongside `_BASE_IDX`, because the same numeric offset can mean different hardware depending on aperture/base index. For virtualization-related behavior, focus on PF/VF doorbell, mailbox, `VF_*_EN/STATUS`, GPUIOV, ATS/ARI, and per-VF config sections. For reliability/debug work, the RAS parity, poison, trap, AER, BME, PASID, and atomic error-log registers are the key visible families.

### Chunk 4: `chunk-170d74eaeb68-00004-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_offset.h`

This chunk is the tail of an AMDGPU NBIO 7.9.0 register-offset header. It defines C preprocessor constants for per-virtual-function NBIF/BIF/RCC register offsets and their associated `*_BASE_IDX` values. There are no functions, structs, or executable logic here; it is ABI/hardware-description data consumed by driver code that performs MMIO/register access.

Important visible symbol groups:

- `regRCC_DEV0_EPF0_VF*_GFXMSIX_*`: MSI-X table-style registers for vectors 0-3, with `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL`, plus `GFXMSIX_PBA`.
- `regBIF_BX_DEV0_EPF0_VF*_...`: BIF virtual-function registers covering BME status, atomic error log, doorbell GPA aperture base/control, HDP coherency flush/invalidate controls, GPU HDP flush request/done, transaction pending, address LUT bypass, and mailbox transmit/receive/control/interrupt registers.
- `regBIF_BX_DEV0_EPF0_VF*_MM_INDEX`, `MM_DATA`, `MM_INDEX_HI`: indexed register access constants under `SYSPFVFDEC`.
- `regRCC_DEV0_EPF0_VF*_RCC_*`: RCC error log, doorbell aperture enable, memory-size/configuration, reserved config, and IOV function identifier.

The naming encodes hardware hierarchy: `DEV0`, `EPF0`, and `VF0` through `VF7`. Offsets are mostly repeated across VFs, suggesting each VF exposes the same logical register layout. Visible base index values are significant: `SYSPFVFDEC` uses base index `0`, BIF/RCC PF/VF decode blocks use `2`, and MSI-X `BIFDEC2` registers use `4`.

Dependencies are implicit: this header depends on C preprocessor inclusion and on AMDGPU register-access helpers elsewhere interpreting `reg...` and `reg..._BASE_IDX` pairs correctly. No bit masks, field shifts, or access semantics are present in this chunk.

Integration role: this file provides stable symbolic names for NBIO 7.9.0 hardware register addresses used by AMD DRM driver code, especially SR-IOV or virtual-function paths involving doorbells, mailbox communication, HDP coherency, and MSI-X interrupt setup.

Risks and study notes: the file is highly repetitive and likely generated, so copy/paste or generator errors in one offset/base-index pair could silently break a VF path. The constants are untyped macros, so consumers get no compile-time protection against mixing offsets from different blocks or VFs. This chunk starts mid-file and ends at `#endif`, so include guards, earlier physical-function definitions, and any generation metadata are not visible here.
