# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`
Chunk count: 14

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h/chunk-9e7f95d3e652-00001-of-00014_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h/chunk-9e7f95d3e652-00002-of-00014_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h/chunk-9e7f95d3e652-00003-of-00014_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h/chunk-9e7f95d3e652-00004-of-00014_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h/chunk-9e7f95d3e652-00005-of-00014_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h/chunk-9e7f95d3e652-00006-of-00014_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h/chunk-9e7f95d3e652-00007-of-00014_research.md` |
| 8 | 1835008-2097152 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h/chunk-9e7f95d3e652-00008-of-00014_research.md` |
| 9 | 2097152-2359296 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h/chunk-9e7f95d3e652-00009-of-00014_research.md` |
| 10 | 2359296-2621440 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h/chunk-9e7f95d3e652-00010-of-00014_research.md` |
| 11 | 2621440-2883584 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h/chunk-9e7f95d3e652-00011-of-00014_research.md` |
| 12 | 2883584-3145728 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h/chunk-9e7f95d3e652-00012-of-00014_research.md` |
| 13 | 3145728-3407872 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h/chunk-9e7f95d3e652-00013-of-00014_research.md` |
| 14 | 3407872-3475033 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h/chunk-9e7f95d3e652-00014-of-00014_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-9e7f95d3e652-00001-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`

**Purpose:** Partial AMD GPU NBIO 7.2.0 register-offset header. It defines preprocessor constants mapping PCIe/NBIO configuration-space register names to byte offsets. The chunk contains only `#define` address constants and address-block comments; no functions, structs, bitfields, or executable code are visible.

**Important symbols/configuration:** The file is protected by `_nbio_7_2_0_OFFSET_HEADER`. Visible address blocks include NBIF root-complex config spaces for `DEV0_RC` and `DEV1_RC`, endpoint-function config spaces `DEV0_EPF0` through `DEV0_EPF6`, and PCIe bridge/root-port-like blocks `cfgBIFPLR0` plus the start of `cfgBIFPLR1`. Constants cover standard PCI config header fields (`VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, BARs, interrupt fields), PCIe capabilities, MSI/MSI-X, AER, ACS, ATS, PASID, SR-IOV, TPH, DPA, LTR, ARI, DLF, 16GT PHY/link registers, lane equalization/margining, and AMD GPU IOV vendor-specific GPUIOV registers.

**Dependencies:** This header has no includes in the visible chunk and depends only on C preprocessor use by consumers. It is likely consumed by AMD DRM register-access code alongside matching mask/shift headers, but that is not visible here.

**Integration role:** These macros provide stable symbolic names for hardware register offsets so driver code can access NBIO/PCIe config-space registers without hard-coded numeric literals. The repeated offset layouts across `EPF*`, `RC`, and `BIFPLR*` blocks let higher-level code select a block-specific prefix while using the same PCIe capability concepts.

**Risks:** Offsets are ABI/hardware-contract data; a wrong value can cause reads/writes to the wrong config register. Some names intentionally alias the same offset depending on mode/width, such as MSI address/data/mask variants at `0x00a8`, `0x00ac`, and `0x00b0`, so consumers must know the active capability format. The provided chunk is truncated at `cfgBIFPLR1_MSI_CAP_LIS`, so the file’s later definitions and closing guard are not visible.

**Study notes:** Treat this as generated or hardware-derived register metadata rather than logic. Compare blocks by prefix: `RC` blocks expose bridge/root-complex fields like slot/root status, while `EPF` blocks expose endpoint BARs, MSI-X, SR-IOV, PASID, and GPUIOV virtualization registers. Pay attention to units: offsets are byte offsets within each listed address block whose visible base address is `0x0`, not absolute MMIO addresses by themselves.

### Chunk 2: `chunk-9e7f95d3e652-00002-of-00014`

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

### Chunk 3: `chunk-9e7f95d3e652-00003-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`

Partial header chunk defining AMD NBIO 7.2.0 register offset macros for PCIe/BIF/RCC-related address blocks. The file is data-only C preprocessor source: it exposes symbolic register names and base-index macros, with no functions, structs, includes, or executable logic visible here.

Purpose: provide stable symbolic offsets for AMDGPU register access code. Each `reg...` macro maps a hardware register name to a word-style hexadecimal offset, and each matching `..._BASE_IDX` macro maps to base index `5`, likely consumed by common register read/write helpers elsewhere.

Important symbols/configuration visible:
- `regBIF_CFG_DEV0_RC0_*`, `regBIF_CFG_DEV1_RC0_*`, `regBIF_CFG_DEV2_RC0_*`: PCI config-space style root-complex/device registers, including vendor/device IDs, command/status, BARs, bridge windows, PCIe capabilities, MSI, AER, ACS, Data Link Feature, 16GT PHY, equalization, and lane margining registers.
- DEV1 starts at offsets `0x0400...`; DEV2 starts at `0x0800...`, mirroring the DEV0 layout from earlier in the file.
- `regBIF_BX_PF1_MM_INDEX`, `regBIF_BX_PF1_MM_DATA`, `regBIF_BX1_PCIE_INDEX/DATA`: indirect MMIO/PCIe index-data access registers.
- `regBIF_BX1_BIOS_SCRATCH_*`, `regBIF_BX1_SBIOS_SCRATCH_*`: BIOS/SBIOS scratch registers.
- `regRCC_STRAP*`, `regRCC_DEV*`, `regRCC_EP_*`, `regRCC_DWN_*`, `regRCC_DWNP_*`: strap, endpoint, downstream, downstream-port, and RCC control register offsets across device/port variants.
- `regBIF_BX1_*` and `regBIF_BX_PF1_*`: BIF control, interrupt, doorbell, HDP coherency flush/invalidate, mailbox, VF enable/status, ring buffer, GPUIOV, and pad-control registers.
- `regBIFC_*`, `regNBIF_STRAP_BIOS_CNTL`, `regMISC_SCRATCH`, `regINTR_LINE_*`: miscellaneous NBIF/BIFC control, interrupt, DMA attribute override, and error-log registers near the end of the chunk.

Dependencies: none visible in this chunk beyond C preprocessor consumers. The macros are intended to be included by driver code that knows how to combine register offsets with base indices and address block bases. Address block comments document hardware block names and base addresses, but the macros themselves carry only offsets and `BASE_IDX`.

Integration role: this header is part of AMDGPU ASIC register metadata. It lets implementation code avoid hard-coded numeric offsets when programming NBIO PCIe, virtualization, mailbox, doorbell, reset, power, and error-handling hardware paths.

Risks:
- Many distinct symbolic names intentionally alias the same offset, reflecting packed hardware registers or different bitfields in one register. Consumers must use matching mask/shift definitions from other headers; these offset macros alone are insufficient for safe field manipulation.
- The layout is highly repetitive across devices/functions. Copy-generation errors would be hard to notice manually, especially around DEV0/DEV1/DEV2 offset deltas and EPF strap numbering.
- This chunk begins mid-file and ends truncated at `regBIFC_GSI_CNTL`, so include guards, earlier DEV0 declarations, trailing declarations, and related masks are not visible.
- Base index `5` is uniform in this chunk; code assuming that globally should still verify other chunks/files.

Study notes: read this as generated hardware ABI data, not hand-authored logic. The key pattern is address-block comment, base address comment, then `regNAME` plus `regNAME_BASE_IDX`. For PCIe capability areas, offsets follow config-space-like sequencing; for RCC/BIF blocks, offsets cluster by device, endpoint/downstream role, PF/VF virtualization, straps, and mailbox/HDP coherency operations.

### Chunk 4: `chunk-9e7f95d3e652-00004-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`

**Purpose:** Partial AMDGPU register-offset header for NBIO 7.2.0. This chunk is entirely preprocessor constants mapping symbolic NBIO/BIF/PCIe configuration register names to numeric offsets plus matching `_BASE_IDX` values, mostly `5`.

**Important symbols/configuration:**
- BIF/NBIO control and telemetry registers around `0xe829`-`0xe8d2`: PASID, SDP, ATHUB activity, performance counters, power break, atomic/PASID error logs, OBFF, virtual wire, clock/power controls, timeout detection, and pool credit allocation.
- Reset block `nbio_nbif0_bif_rst_bif_rst_regblk`, base `0x10100000`: hard/soft reset controls, FLR reset controls for `DEV0`-`DEV2` / `PF0`-`PF7`, D-state values, interrupt status/mask registers.
- RAS block `nbio_nbif0_bif_ras_bif_ras_regblk`: central/leaf RAS control/status and IOHUB RAS integration registers.
- SION decoder block: repeated client lane/class scheduling and pool-credit registers, plus `regSION_CNTL_REG0/1`.
- PCIe config decode blocks for `DEV0_EPF0`, `EPF1`, `EPF2`, and start of `EPF3`, with standard config-space-like fields: vendor/device ID, command/status, BARs, MSI/MSI-X, PCIe capabilities, AER, ACS, ATS, PASID, ARI, SR-IOV, TPH, 16GT PHY, margining, resizable BARs, and AMD GPUIOV vendor-specific registers.

**Dependencies:** No includes, functions, structs, or conditional compilation are visible in this chunk. Consumers depend on these macro names as constants for register access; bitfield masks/shifts are not present here.

**Integration role:** This header is part of the AMD DRM ASIC register map. It provides the symbolic offset layer used by driver code to address NBIO, reset, RAS, PCIe configuration, virtualization, and error-reporting registers without hardcoding numeric offsets.

**Risks:**
- Many symbolic names intentionally share the same numeric offset because they represent fields within the same DWORD, e.g. `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, MSI data variants, and control/status pairs. Callers need the corresponding mask/shift definitions elsewhere.
- Register groups are highly repetitive across EPFs with offset strides such as `0x10000`, `0x10400`, `0x10800`, `0x10c00`; copy/paste or generation errors would be hard to spot manually.
- All visible `_BASE_IDX` values are `5`; using the right base index is as important as the offset for correct register access.
- This is hardware-facing source: incorrect writes to reset, FLR, D-state, RAS, PASID, SR-IOV, or GPUIOV registers could affect device stability or virtualization isolation.

**Study notes:** Treat this file as generated register metadata, not behavioral logic. When reading driver code using these symbols, pair each `reg...` offset with its mask/shift header and the register access macro in use. Pay special attention to shared-offset field aliases and to address-block comments, since the same numeric-looking register pattern can belong to different PCIe endpoint function windows.

### Chunk 5: `chunk-9e7f95d3e652-00005-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`

This chunk is a generated-style AMDGPU NBIO 7.2.0 register offset header. It contains only preprocessor constants mapping NBIO/BIF PCIe configuration register names to numeric offsets, plus companion `_BASE_IDX` constants. The visible portion starts mid-`DEV0_EPF3` and continues through complete blocks for `DEV0_EPF4`, `DEV0_EPF5`, `DEV0_EPF6`, `DEV0_EPF7`, a large `DEV1_EPF0` block, and the start of `DEV1_EPF1`.

Important symbols are the `regBIF_CFG_*` macros. Each address block comment names a PCIe endpoint/function decode region and gives a byte base address, while the macros use smaller register offsets such as `0x11000`, `0x11400`, `0x11800`, `0x11c00`, `0x12000`, and `0x12400`. The visible `_BASE_IDX` values are consistently `5`, which likely selects the NBIO register aperture/base used by AMDGPU register access helpers elsewhere. The blocks are highly regular: PCI config header fields, BAR registers, capability lists, power management, PCIe capability, MSI/MSI-X, AER, BAR enhanced capability, DPA, ACS, PASID, ARI, and TPH requester table entries.

Several macro names intentionally share the same offset because they describe fields packed into the same PCI config dword: examples include `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, `DPA_STATUS`/`DPA_CNTL`, `ACS_CAP`/`ACS_CNTL`, `PASID_CAP`/`PASID_CNTL`, and `ARI_CAP`/`ARI_CNTL`. The TPH steering table macros also pair two entries per offset, e.g. `_TPH_ST_TABLE_0` and `_1` both at the same register. `DEV1_EPF0` has extra visible capability groups not present in the shorter `DEV0_EPF4`-`EPF7` blocks: virtual channel registers, secondary PCIe lane equalization registers, LTR, data link feature, 16GT PHY/link/equalization registers, and lane margining controls/status for lanes 0-15.

Dependencies are implicit C preprocessor consumers: this header does not include code, types, or functions. It is meant to be included by AMDGPU/NBIO implementation code or register accessor macros that combine `reg...` offsets with `_BASE_IDX` values. Its integration role is ABI/binary-tooling-relevant because these constants encode hardware register layout; incorrect offsets would cause reads/writes to target the wrong PCIe config registers.

Risks: the file is repetitive and likely generated, so manual edits are error-prone. Shared offsets are not necessarily duplicates to remove; they represent different bitfields in one register. The chunk is partial, ending at `regBIF_CFG_DEV1_EPF1_0_PCIE_CAP_LIST`, so any conclusions about the full `DEV1_EPF1` block or header guards/includes are unavailable. Study this as a register map: compare block stride patterns first, then examine exceptional capability groups like `DEV1_EPF0` where hardware feature coverage differs from the regular endpoint-function blocks.

### Chunk 6: `chunk-9e7f95d3e652-00006-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`

Partial-view notes for this chunk:

- **Purpose:** This header is a register-offset table for NBIO/PCIe-facing hardware blocks. It exposes C preprocessor macros mapping symbolic register names to numeric offsets, grouped by hardware “addressBlock” comments and base addresses.
- **What is visible here:** The chunk covers the tail of `DEV1_EPF1`, then large blocks for `DEV2_EPF0`, `DEV2_EPF1`, `DEV2_EPF2`, and PCIe bridge/port logic `BIFPLR0` plus the start of `BIFPLR1`.
- **Important symbols/configuration:** Every register has a `reg...` macro and a paired `..._BASE_IDX` macro, almost always `5` in this chunk. The register families mirror PCI/PCIe config-space structure:
  - Standard config header fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, BARs, `CAP_PTR`.
  - PCIe capability blocks: `PCIE_CAP`, `DEVICE_CAP/CNTL/STATUS`, `LINK_CAP/CNTL/STATUS`, `DEVICE_CAP2`, `LINK_CAP2`.
  - Interrupt capability blocks: `MSI_*`, `MSIX_*`.
  - Error/reporting blocks: `PCIE_ADV_ERR_*`, `PCIE_HDR_LOG*`, `PCIE_TLP_PREFIX_LOG*`, `PCIE_ROOT_ERR_*`, `PCIE_RP_PIO_*`.
  - Advanced feature blocks: `ACS`, `PASID`, `ARI`, `LTR`, `TPH`, `DPA`, `DLF`, `PHY_16GT`, `MARGINING`, `DPC`, `L1_PM_SUB`, `CCIX`.
- **Naming/patterns:** Names encode hierarchy: block type, device/function, and register. Example: `regBIF_CFG_DEV2_EPF0_0_PCIE_LINK_CNTL2` is for BIF config, device 2, endpoint function 0, instance 0. `BIFPLR0`/`BIFPLR1` appear to be PCIe bridge/port register spaces rather than endpoint config spaces.
- **Dependencies:** This file is only useful together with code that performs register/MMIO/config-space accesses using these exact offsets, and usually with separate bitfield-mask headers. The macros themselves contain no field definitions or accessors.
- **Integration role:** This is ABI-critical hardware description data. Driver code, firmware-facing code, tracing/debug tooling, and low-level bring-up logic depend on these offsets staying numerically exact for NBIO 7.2.0 hardware.
- **Risks:** Many symbols intentionally alias the same offset for different subfields or views, e.g. `DEVICE_CNTL`/`DEVICE_STATUS`, `MSI_MSG_ADDR_HI`/`MSI_MSG_DATA`, repeated TPH and lane-equalization table entries sharing dwords. Misreading these as unique registers would cause bad programming. The file is highly repetitive and likely generated; manual edits would be error-prone.
- **Study notes:** Read this as a map, not logic. The most useful way to study it is by block:
  - `DEV*_EPF*` blocks: endpoint PCIe config spaces.
  - `BIFPLR*` blocks: port/bridge/root-complex-style capability space, including root error, DPC, equalization, margining, and CCIX-related registers.
  - The `base address` comments plus the per-register offsets define how each block is laid out; the macro values themselves are the main payload of the file.

### Chunk 7: `chunk-9e7f95d3e652-00007-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`

Partial chunk of a generated AMDGPU NBIO 7.2.0 register-offset header. It defines C preprocessor constants for PCIe/BIF PLR configuration/decode register offsets and their register-base index macros. The chunk starts mid-definition in the `BIFPLR1_0` area and ends mid-definition in `BIFPLR5_0`, so boundaries are incomplete.

Important symbols are the `regBIFPLR{1..5}_0_*` macros and paired `regBIFPLR{1..5}_0_*_BASE_IDX` macros. Every visible `*_BASE_IDX` is `5`. Visible address blocks include `nbio_pcie0_bifplr2_cfgdecp` through `nbio_pcie0_bifplr5_cfgdecp`, with comments giving base addresses `0x11102000`, `0x11103000`, `0x11104000`, and `0x11105000`. The register constants themselves progress by PLR instance, for example `BIFPLR2_0` around `0x400800`, `BIFPLR3_0` around `0x400c00`, `BIFPLR4_0` around `0x401000`, and `BIFPLR5_0` around `0x401400`.

The register families cover PCI/PCIe config-space style fields: vendor/device IDs, command/status, class/revision, bridge windows, interrupt fields, MSI/MSI map, SSID, PCIe capability registers, virtual channel capability/resource registers, device serial number, Advanced Error Reporting logs/status/masks, secondary PCIe capability, lane equalization, ACS, multicast, L1 PM substate, DPC, root port PIO error reporting, ESM, data link feature, 16GT PHY/link controls, lane margining, CCIX, and CCIX ESM/transition controls.

Several macros intentionally alias the same numeric offset because they name packed fields within the same register dword: examples include `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, `DEVICE_CNTL`/`DEVICE_STATUS`, `LINK_CNTL`/`LINK_STATUS`, capability-list/header pairs, control/status pairs, and lane margining control/status pairs. Lane-related registers also group multiple lanes per dword, such as 16GT equalization controls where lanes 0-3 share one offset, 4-7 share the next, and so on.

Dependencies are purely preprocessor-level in the visible chunk: no includes, functions, structs, or type definitions appear here. Its integration role is to provide symbolic register addresses for AMDGPU/NBIO code that includes this generated ASIC register header and performs register access elsewhere.

Risks and study notes: treat the duplicate offsets as intentional field aliases, not copy-paste errors. Manual edits are high risk because the register sequence is large, repetitive, and hardware-specific. The uniform `BASE_IDX 5` is part of the addressing contract for these macros. Since the chunk is truncated at both ends, do not assume it contains full guard macros, include dependencies, all PLR instances, or the complete `BIFPLR5_0` block.

### Chunk 8: `chunk-9e7f95d3e652-00008-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`

This chunk is a generated-style AMDGPU NBIO 7.2.0 register offset header. It exposes preprocessor constants mapping NBIO/PCIe register symbolic names to register offsets plus matching `_BASE_IDX` constants. The visible region covers the tail of `BIFPLR5_0`, a complete `BIFPLR6_0` PCIe config decode block, replicated per-port PCIe directory blocks `BIFP0` through `BIFP6`, the shared `PCIE` directory block, and NBIO fast register / miscellaneous blocks.

Important symbols are all `#define` macros. Each register has an offset such as `regBIFPLR6_0_VENDOR_ID 0x401800` and a companion base index such as `regBIFPLR6_0_VENDOR_ID_BASE_IDX 5`. Address block comments document hardware base addresses, for example `nbio_pcie0_bifplr6_cfgdecp` at `0x11106000`, `nbio_pcie0_bifp0_pciedir_p` at `0x11140000`, and shared `nbio_pcie0_pciedir` at `0x11180000`.

The `BIFPLR6_0` block mirrors PCI/PCIe configuration space concepts: vendor/device IDs, command/status, bridge windows, capability pointers, MSI, SSID, vendor-specific capability, VC, serial number, AER, secondary PCIe capability, ACS, multicast, L1 PM substates, DPC, ESM, DLF, 16GT PHY capability, lane equalization, margining, CCIX, and 20GT/25GT ESM equalization controls. Several symbolic names intentionally share the same register offset where fields live in the same dword, such as `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, `DEVICE_CNTL`/`DEVICE_STATUS`, and many lane-control aliases.

The `BIFP0`-`BIFP6` blocks define per-port PCIe protocol/link-control registers with a regular stride: `BIFP0` begins at `0x410000`, `BIFP1` at `0x410400`, `BIFP2` at `0x410800`, etc. They include TX/RX control, requester ID, replay/ACK/credit accounting, CCIX port controls, flow control for VC0/VC1, error injection, AER private trigger/mask, link controller state/control registers, lane/order/strap registers, L1 PM substate registers, ECC/HPGI/perf counters, fine-grain clock-gating overrides, and save/restore slots.

The shared `PCIE` block contains global PCIe controller registers: NAK counters, config/control registers, tracking address/control, AER mask, TX/RX last TLP logs, I2C register access, LC status/state, CCIX control and port mapping, SDP attributes, performance counters, straps, PRBS test/status/error counters, software reset controls, CPM controls, SMN aperture IDs, lane-count controls, power-gating controls, RX margining settings, and presence-detect selection.

Dependencies are implicit: this header is consumed by AMDGPU driver C code and neighboring generated ASIC register headers. It provides only numeric constants and no functions, types, or includes in the visible chunk. Integration likely happens through register access helpers/macros elsewhere that combine `reg...` offsets with `_BASE_IDX` to read/write MMIO, SMN, or indexed register apertures.

Risks are mostly hardware-definition risks. A wrong offset or base index can make the driver touch the wrong register, which is especially sensitive for link training, power management, reset, error injection, AER/DPC, and CCIX controls. Duplicate offsets are not necessarily errors because many names identify bitfields within the same dword; consumers must use the matching mask/shift definitions from other headers rather than treating aliases as independent storage. The chunk starts and ends mid-file, so surrounding include guards, earlier address blocks, trailing macros, and field masks are not visible.

Study notes: recognize the naming hierarchy: `regBIFPLR6_0_*` is PCIe config/capability space for one root/port-like block, `regBIFP{n}_*` is per-port PCIe link/protocol register space, and `regPCIE_*` is shared controller state. The repeated per-port stride and repeated lane groups are useful for validating generated tables or writing scripts, but source users should prefer these symbols over recomputing offsets manually.

### Chunk 9: `chunk-9e7f95d3e652-00009-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`

Partial generated AMD NBIO 7.2.0 register-offset header. This chunk is entirely C preprocessor `#define` data: symbolic register names mapped to numeric offsets plus matching `_BASE_IDX` macros, almost all with base index `5`. No functions, structs, enums, bitfield masks, or executable logic are visible.

Purpose: provide stable symbolic names for AMDGPU/NBIO low-level register access code. Visible blocks cover trap request/response registers, 16 trap comparators, SB bridge-style registers, MCA SMN interrupt registers, RAS/parity/error-action registers, NBIF/BIF indirect MMIO and PCIe registers, RCC strap/device/endpoint/downstream registers, GDC doorbell/power/DPM controls, MSI-X vector table/PBA registers, and PCIe root-port config-space mirrors for `BIFPLR0_1` and `BIFPLR1_1`.

Important visible patterns:
- `regTRAP_*` and `regTRAP0_*` through `regTRAP15_*`: trap status, request/response payload registers, and address/command/mask controls.
- `regPARITY_*`, `regRAS_*`, `reg*ACTION_CONTROL`, `regSYNCFLOOD_STATUS`, `regNMI_STATUS`, `regPOISON_*`, `regAPML_*`: RAS/error reporting and error-action configuration.
- `regBIF_BX2_*`, `regBIF_BX_PF2_*`: BIF/NBIF MMIO index/data, BIOS scratch, CAM remap, interrupts, doorbells, HDP coherency flush/invalidate, GPUIOV, mailbox, ring buffer, VF controls, and pad controls.
- `regRCC_*`: RCC straps, PCIe endpoint/downstream controls, DPA power allocation aliases, GPUIOV/host VM, bus numbering, peer framebuffer offsets, and link controls.
- `regGDC1_*`: GDC/SHUB controls, doorbell ranges for SDMA/IH/VCN/RLC, ATDMA, power gating, and SHUBCLK DPM counters/weights.
- `regRCC_DEV0_EPF0_1_GFXMSIX_*`: MSI-X vector address/data/control definitions and pending bit array aliases.
- `regBIFPLR0_1_*` and `regBIFPLR1_1_*`: PCIe config/capability register map, including standard PCI header fields, MSI, vendor-specific caps, VC, serial number, AER, ACS, multicast, L1 PM substates, DPC, ESM, data link feature, 16GT PHY, lane equalization, lane margining, and CCIX-related entries.

Dependencies are implicit: consumers must use the AMDGPU register access conventions that pair `regFOO` with `regFOO_BASE_IDX`. The chunk itself has no includes or guards visible, and provides offsets only; field interpretation must come from corresponding mask/shift headers or hardware documentation not present here.

Integration role: this header is ABI/binary-tooling relevant because the numeric constants encode hardware register addresses. Any change can redirect MMIO/config-space reads or writes. Several symbols intentionally share the same address, likely representing fields packed into one register or generated aliases, for example PCI config header fields, MSI data variants, DPA substate allocations, MSI-X aliases, and lane equalization groups.

Risks:
- Some offsets are very large, e.g. `0x3fff7bfc2400`, so consumers must use types wide enough for these constants.
- Repeated addresses are normal in this style but dangerous for naive tooling that assumes one symbol per offset.
- This chunk begins mid-file and ends mid-definition, so include guards, earlier base blocks, and the final `regBIFPLR1_1_LANE_2_MARGINING_LANE_STATUS` line are not visible.
- Hand-editing generated offset tables risks desynchronizing from hardware specs and companion bitfield headers.

Study notes: treat names as structured hardware paths. Prefixes identify subsystem and instance (`TRAP`, `RAS`, `BIF_BX2`, `RCC_DEV0`, `GDC1`, `BIFPLR0/1`), while suffixes identify register purpose. For analysis scripts, preserve duplicate-name-to-address relationships, parse `_BASE_IDX` separately, and keep address block comments because they provide the only visible grouping metadata in this chunk.

### Chunk 10: `chunk-9e7f95d3e652-00010-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`

This chunk is a generated-style AMD GPU register offset header for NBIO 7.2.0 PCIe bridge/root-port configuration decode blocks. It consists entirely of preprocessor `#define` constants mapping symbolic register names to large hexadecimal register offsets plus companion `_BASE_IDX` constants, almost all set to `5`.

Important visible symbol families:

- `regBIFPLR1_1_*`: tail end of a prior block, covering PCIe lane margining, CCIX capability/control/status, and ESM lane equalization at `20GT` and `25GT`.
- `regBIFPLR2_1_*` through `regBIFPLR5_1_*`: complete repeated blocks for `nbio_pcie0_bifplr{2..5}_cfgdecp`, with comments giving base addresses `0xfffe0000b000` through `0xfffe0000e000`.
- `regBIFPLR6_1_*`: beginning of the next repeated block for base address `0xfffe0000f000`, truncated mid-definition in this chunk.

Each block exposes PCI/PCIe configuration-space style registers: vendor/device IDs, command/status, class/revision, bridge window registers, interrupt fields, capability pointers, power management, PCIe capability, MSI, SSID, MSI map, vendor-specific enhanced capabilities, virtual channel, device serial number, AER, secondary PCIe capability, ACS, multicast, L1 PM substates, DPC, RP PIO logging, ESM, data link feature, 16GT PHY capability, margining, CCIX, and CCIX transport registers.

Several symbols intentionally alias the same address because they represent different fields in the same config dword, for example `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, `DEVICE_CNTL`/`DEVICE_STATUS`, `LINK_CNTL`/`LINK_STATUS`, and many lane control/status pairs. Lane equalization registers are also grouped: two PCIe lane equalization controls per dword for standard PCIe lanes, and four lanes per dword for 16GT/20GT/25GT ESM-style controls.

Dependencies are implicit: this header provides constants for other AMD DRM driver code that performs MMIO/register access through macros or helper functions defined elsewhere. No functions, structs, includes, or conditional compilation are visible in this chunk.

Integration role: this is ABI/binary-tooling-relevant hardware description data. Consumers use these symbolic offsets to address ASIC registers without hard-coding numeric addresses in driver logic. The repeated `BIFPLR*_1` pattern suggests multiple PCIe logical root-port instances sharing the same register layout at offset-spaced address blocks.

Risks and cautions:

- Editing numeric constants is high risk: one wrong offset can make driver code read/write the wrong hardware register.
- Aliased addresses are expected and should not be deduplicated mechanically.
- The chunk begins and ends mid-file, so include guards, generation metadata, related masks/shifts, and neighboring blocks are not visible.
- The very large constants require consumers and tooling to preserve width correctly; truncation to 32-bit types would be unsafe unless the access layer explicitly expects encoded offsets.

Study notes: read this as a register map, not handwritten logic. The main pattern is block repetition with a fixed layout and changing address ranges: `BIFPLR2_1` starts at `0x3fff7bfc2c00`, `BIFPLR3_1` at `0x3fff7bfc3000`, `BIFPLR4_1` at `0x3fff7bfc3400`, and `BIFPLR5_1` at `0x3fff7bfc3800`. The visible register names mirror PCIe capability structures, so PCIe spec terminology is the best guide for understanding symbol meaning.

### Chunk 11: `chunk-9e7f95d3e652-00011-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`

This chunk is a generated-style AMDGPU NBIO 7.2.0 register offset header. It defines C preprocessor constants mapping PCIe/NBIO configuration-space register names to encoded register offsets, plus a paired `*_BASE_IDX` value, consistently `5` in the visible section. There is no executable logic here; the file is ABI/hardware-description data consumed by driver code that needs stable symbolic names for MMIO/config register access.

Important visible symbol families include:

- `regBIFPLR6_1_*`: PCIe root/bridge-like configuration registers, including standard PCI config fields, MSI, power management, PCIe capabilities, AER logs, DPC, ESM, CCIX, 16GT/20GT/25GT equalization, lane margining, and multicast/ACS capability registers.
- `regBIF_CFG_DEV{0,1,2}_RC1_*`: repeated root-complex configuration register maps for `dev0`, `dev1`, and `dev2`, with comments naming address blocks such as `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp` and base addresses like `0xfffe00041000`, `0xfffe00042000`, and `0xfffe00043000`.
- `regBIF_CFG_DEV0_EPF0_1_*`: endpoint function 0 configuration register map beginning at visible base address `0xfffe12100000`. This includes endpoint BARs, MSI/MSI-X, PCIe AER, resizable BAR, ATS, PASID, SR-IOV, TPH requester, VF resize BARs, and GPU IOV vendor-specific registers.

The constants often intentionally alias the same address for fields sharing a PCI config dword. Examples include `VENDOR_ID` and `DEVICE_ID`, `COMMAND` and `STATUS`, `DEVICE_CNTL` and `DEVICE_STATUS`, lane status/control pairs, and multiple packed lane equalization entries. This is expected for register field naming, but consumers must use the corresponding mask/shift header or bitfield definitions elsewhere; this chunk only gives offsets.

Dependencies are implicit: driver code likely includes this header alongside AMD register access helpers and related mask/shift headers. The visible file does not include include guards, includes, or access macros in this chunk, so the exact inclusion contract is unavailable. The only configuration metadata visible is address-block comments, base addresses, symbolic register names, hexadecimal offsets, and base index values.

Integration role: these definitions let AMDGPU NBIO/PCIe code refer to hardware registers by semantic names rather than numeric offsets. The repeated `RC1` device blocks and the endpoint-function block suggest this header supports multiple PCIe root-complex/device instances and GPU virtualization/SR-IOV paths. The `*_BASE_IDX` constants are likely used by register access macros to select the correct register aperture or address base.

Risks and cautions:

- The chunk starts mid-file and ends mid-symbol (`regBIF_CFG_DEV0_EPF0_1_PCIE_VENDOR_SPECIFIC_H`), so surrounding guards, generation provenance, and later definitions are not visible.
- Values are hardware ABI data; manual edits are high risk unless synchronized with the authoritative register database.
- Many symbolic names share the same offset by design. Treating every macro as a distinct 32-bit register would be wrong.
- Large encoded constants such as `0x3fff80800140` exceed ordinary 32-bit offsets, so consumers and tooling must preserve full integer width.
- Repeated blocks differ mostly by address prefix/offset stride; copy/paste or generation errors would be difficult to spot without comparing against the hardware spec.

Study notes: read this header as a register map, not as implementation code. Track naming structure from broad block to function: `BIF_CFG_DEV0_EPF0_1_PCIE_SRIOV_*` indicates PCIe SR-IOV registers for device 0 endpoint function 0 instance 1. For debugging, pair these offsets with the associated mask/shift definitions and the driver access macro that interprets `BASE_IDX`.

### Chunk 12: `chunk-9e7f95d3e652-00012-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`

This chunk is a generated register-offset header for NBIO 7.2.0 BIF/PCIe configuration space. It contains only `#define` constants plus `addressBlock`/`base address` comments, mapping named PCIe config registers to numeric offsets for multiple endpoint-function windows: `EPF1` through the start of `EPF6`, with the tail of a preceding `GPUIOV_UVD1SCH_*` block also visible.

Important symbols and layout:
- Naming is systematic: `regBIF_CFG_DEV0_EPF<n>_1_<REGISTER>` and paired `..._BASE_IDX`, almost always `5` in this chunk.
- Each `addressBlock` comment marks a per-function config-space decode block, e.g. `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp` at base `0xfffe12101000`, then `EPF2` at `...2000`, `EPF3` at `...3000`, etc.
- Standard PCIe config/header fields are present first: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, class-code fields, BARs, ROM, interrupt fields.
- Capability and extended-capability coverage is broad: PM, PCIe core capability, MSI/MSI-X, AER, BAR sizing, power budgeting, DPA, ACS, ATS, PRI/page request, PASID, multicast, LTR, ARI, SR-IOV, TPH requester, DLF, 16GT PHY/link status, lane equalization, lane margining, VF resize BAR.
- `EPF1` additionally exposes a large GPU-virtualization vendor-specific area under `...PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*`, including mailbox registers, reset/interrupt control, total FB / offsets / region metadata, `VF0_FB` through `VF30_FB`, and scheduler tables for `UVDSCH`, `VCESCH`, `GFXSCH`, and `UVD1SCH`.

Dependencies and integration role:
- This header has no executable code; its role is ABI-like register naming for low-level driver code that reads/writes NBIO/BIF config-space registers.
- The repeated offset families imply consumers can write generic per-EPF handling by token pasting or table-driven selection rather than hardcoding raw addresses.
- The visible content is tightly coupled to PCIe/SR-IOV/GPUIOV hardware layout; changing names or values would directly affect register programming.

Risks:
- It is mechanically repetitive and therefore easy for humans to misread; one wrong macro or wrong EPF block selection would silently target a different function’s config space.
- Many logical subfields share the same dword offset (`VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, lane pairs, etc.), so correct bitfield definitions must exist elsewhere; this file alone does not protect against field-width mistakes.
- `EPF1` and `EPF2+` are not identical: `EPF1` has richer GPUIOV/SR-IOV/16GT/margining content, while later EPFs shown here look more limited. Code assuming all EPFs expose the same capability set would be fragile.
- The `VF0_FB`..`VF30_FB` sequence suggests fixed per-VF resource slots; any off-by-one interpretation in consumer code would map framebuffer quotas or metadata to the wrong VF.

Study notes:
- Treat this as an address catalog, not a semantic spec; meanings of bits and fields must come from companion mask/shift headers or hardware docs.
- The most important structure in this chunk is the hierarchy: `EPF block` -> `standard PCIe header` -> `capability chains` -> `AMD GPUIOV vendor-specific registers`.
- For reverse engineering or audit work, start with `EPF1` because it shows the fullest virtualization feature surface, then compare later EPF blocks for what is replicated versus omitted.

### Chunk 13: `chunk-9e7f95d3e652-00013-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`

This chunk is a generated-style AMDGPU NBIO 7.2.0 register offset header. It defines preprocessor constants for PCIe/BIF configuration-space registers under several NBIO address blocks. The file content shown is data-only: `#define` register names mapped to large hexadecimal offsets, plus matching `_BASE_IDX` constants, all visible `_BASE_IDX` values being `5`.

Important visible register groups include `BIF_CFG_DEV0_EPF6_1`, `DEV0_EPF7_1`, `DEV1_EPF0_1`, `DEV1_EPF1_1`, `DEV2_EPF0_1`, and the start of `DEV2_EPF1_1`. Address block comments identify hardware blocks such as `nbio_nbif0_bif_cfg_dev1_epf0_bifcfgdecp` with base addresses like `0xfffe12300000`. The symbolic registers cover standard PCI/PCIe config areas: vendor/device IDs, command/status, BARs, ROM base, capability pointers, MSI/MSI-X, PCIe capabilities, AER, BAR enhanced capability, power budget, DPA, ACS, PASID, ARI, TPH requester tables, and for some endpoints VC, secondary PCIe, lane equalization, LTR, data link feature, 16GT PHY, and lane margining capabilities.

Many symbols intentionally share the same offset, reflecting packed PCI config dwords or capability fields: for example `VENDOR_ID` and `DEVICE_ID`, `COMMAND` and `STATUS`, MSI address/data variants, `DEVICE_CNTL` and `DEVICE_STATUS`, and per-lane table entries that share dwords. Consumers must rely on corresponding mask/shift headers or field definitions elsewhere; this chunk only provides register offsets, not bit layouts.

There are no functions, types, includes, conditionals, or local dependencies visible in this chunk. Its integration role is as a low-level hardware register map consumed by AMDGPU/NBIO code and register access helpers. Because the constants encode hardware ABI, edits are high risk: incorrect offsets or base indices can cause reads/writes to target the wrong PCIe config register. The large offsets such as `0x3fff80880000` also require consumers/macros to preserve sufficient integer width.

Study notes: treat duplicate offsets as normal, not accidental duplication. Compare blocks by prefix and range: endpoint/function blocks are mostly repeated templates with capability differences. `DEV1_EPF0_1` and `DEV2_EPF0_1` expose more advanced PCIe capability ranges than some EPF1/EPF7 blocks in this chunk. The chunk is partial: it begins mid-`DEV0_EPF6_1` definitions and ends mid-`DEV2_EPF1_1`, so include guards, file metadata, earlier blocks, later symbols, and companion mask/shift definitions are not visible here.

### Chunk 14: `chunk-9e7f95d3e652-00014-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_2_0_offset.h`

This chunk is the tail of a generated-style AMD NBIO 7.2.0 register offset header. It defines C preprocessor constants for PCIe/BIF configuration-space register offsets and their associated base-index values, ending with the file’s closing `#endif`.

Important symbols are `regBIF_CFG_DEV2_EPF1_1_*` and `regBIF_CFG_DEV2_EPF2_1_*`. The visible `EPF1` portion covers later PCIe enhanced capabilities such as BAR enhanced capability, power budget, DPA, ACS, PASID, ARI, and TPH requester steering-table entries. The `EPF2` block begins with a comment identifying `addressBlock: nbio_nbif0_bif_cfg_dev2_epf2_bifcfgdecp` and `base address: 0xfffe12502000`, then defines standard PCI config fields (`VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision fields, BARs, ROM, interrupt fields), PCIe capabilities, MSI/MSI-X registers, AER registers, BAR enhanced capability, DPA, ACS, PASID, ARI, and TPH steering-table entries.

Every visible register has a paired `*_BASE_IDX` macro, and all visible base indices are `5`. Register values are large hexadecimal constants in the `0x3fff8090....` range. Several symbolic fields intentionally alias the same register offset because they represent subfields within one config DWORD: for example `VENDOR_ID` and `DEVICE_ID`, `COMMAND` and `STATUS`, `DEVICE_CNTL` and `DEVICE_STATUS`, `DPA_STATUS` and `DPA_CNTL`, and many TPH table pairs.

Dependencies are purely preprocessor-level: this header contributes numeric constants for other AMDGPU/NBIO code to include. There are no functions, types, includes, or runtime logic in the visible chunk.

Its integration role is ABI/hardware-facing: these names give driver code stable symbolic access to NBIO PCIe configuration registers for a specific ASIC register layout. Correct offsets and base indices are critical because callers likely pass these macros into MMIO/config-space access helpers elsewhere.

Risks and study notes: treat this as generated hardware data, not hand-authored logic. Duplicate addresses are not necessarily bugs; many are packed subfields. The main risks are stale or incorrect register maps, using an `EPF1` macro where `EPF2` is intended, or assuming consecutive symbolic table entries mean unique addresses when some entries share the same DWORD.
