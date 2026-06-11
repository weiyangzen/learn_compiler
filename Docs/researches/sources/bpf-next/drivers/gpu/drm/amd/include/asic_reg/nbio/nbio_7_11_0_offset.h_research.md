# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h/chunk-815f915b0796-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h/chunk-815f915b0796-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h/chunk-815f915b0796-00003-of-00004_research.md` |
| 4 | 786432-995588 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h/chunk-815f915b0796-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-815f915b0796-00001-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h`

This chunk is a generated-style AMDGPU NBIO 7.11.0 register offset header. It contains only preprocessor definitions: an MIT-style AMD copyright/license block, include guard `_nbio_7_11_0_OFFSET_HEADER`, address-block comments, register offset macros, and paired `_BASE_IDX` macros.

Important symbols are register address constants grouped by hardware block. Visible groups include NB config scratch registers, NB vendor/device/config registers, FASTREG aperture, NB misc controls, RAS/poison/APML status registers, PSP RAS registers, indirect RC bridge SMN index/data registers, IOMMU L2A controls/perf/error/power-gating registers, IOAPIC feature enable, PCIe/USB4 control registers, and large PCI config-space maps for `BIF_CFG_DEV0_RC0` plus endpoint functions `EPF0`, `EPF1`, and the start of `EPF2`. Most full register definitions pair `regNAME` with `regNAME_BASE_IDX`, and every visible base index is `5`. Some names intentionally share offsets because they are fields or views within the same config dword, e.g. vendor/device IDs, command/status, MSI data variants, PCIe cap/control/status pairs, lane equalization pairs, and SR-IOV fields.

There are no functions, structs, includes, or local dependencies in the visible chunk. Its dependency direction is outward: AMDGPU/NBIO driver code can include it to refer to ASIC-specific register addresses symbolically, likely alongside separate mask/shift headers for bit fields. The `cfg...` definitions at the top expose smaller config offsets such as `cfgNBCFG_SCRATCH_0` and `cfgPCIE_VENDOR_SPECIFIC_ENH_CAP_LIST_GPUIOV`; the `reg...` definitions expose larger encoded register offsets and base-index metadata.

Integration role is hardware-interface plumbing. These constants form part of the driver’s contract with NBIO hardware register layout for this ASIC revision. They are especially relevant to MMIO/SMN/PCI config access code, GPU virtualization/SR-IOV paths, PCIe capability handling, RAS/error handling, IOMMU L2 configuration, and USB4/PCIe link controls. They are not a userspace ABI by themselves, but they are binary-tooling-relevant because incorrect offsets can cause reads/writes to the wrong hardware register.

Risks: macro-only headers provide no type safety, namespace isolation, or validation. Duplicate numeric offsets are normal here but easy to misread as copy/paste mistakes without the matching field mask header. `_BASE_IDX` must stay paired with the correct register offset; using the right address with the wrong base index would be a subtle register-access bug. The chunk ends mid-definition at `regBIF_CFG_DEV0_EPF2_0_PCIE_ARI_CNTL_`, so this is only a partial file view and cannot be treated as syntactically complete.

Study notes: read this as an address map, not executable logic. The address-block comments are the main navigation aid. Track repeated PCIe capability regions by prefix: `RC0` is root complex config, while `EPF0`, `EPF1`, and `EPF2` are endpoint-function config spaces with similar layouts and different base offsets. For behavior, pair these offsets with the corresponding bitfield/mask header and the call sites that perform register reads/writes.

### Chunk 2: `chunk-815f915b0796-00002-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h`

Partial chunk of an AMD DRM ASIC register-offset header for NBIO 7.11.0. It contains C preprocessor `#define`s mapping symbolic NBIF/BIF PCI configuration-space register names to numeric offsets, plus paired `_BASE_IDX` macros. No executable logic, structs, includes, or guards are visible in this chunk.

Important visible blocks:

- `DEV0_EPF3_0` through `DEV0_EPF7_0`, with address-block comments such as `nbio_nbif0_bif_cfg_dev0_epf3_bifcfgdecp` and base addresses `0x10143000` through `0x10147000`.
- `DEV1_RC0`, a root-complex/root-port style block at base address `0x10101000`, offset range starting at `0x0400`.
- `DEV1_EPF0_0`, base address `0x10148000`, offset range starting at `0x12000`.
- Start of `DEV1_EPF1_0`, base address `0x10149000`, offset range starting at `0x12400`; this chunk cuts off during VF resizable BAR definitions.

The symbols model standard PCI/PCIe configuration registers and extended capabilities: vendor/device IDs, command/status, BARs, ROM BAR, capability pointers, PM, PCIe device/link capabilities and controls, MSI/MSI-X, SATA capability registers, vendor-specific capability registers, AER status/mask/severity/header logs, TLP prefix logs, BAR enhanced capabilities, power budget, DPA, ACS, PASID, ARI, RTR, and for some blocks VC, secondary PCIe, 16GT PHY, lane equalization, margining, DLF, LTR, SR-IOV, and VF resize BAR registers. Multiple names intentionally share the same offset when they represent fields within the same DWORD, for example `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, `DEVICE_CNTL`/`DEVICE_STATUS`, or per-lane packed equalization fields.

Every visible `_BASE_IDX` is `5`, indicating these offsets belong to register base index 5 for the consuming AMDGPU register-access macros. The raw offsets advance predictably by function/block: visible endpoint-function groups use repeating PCIe layouts with offsets such as `0x10c00`, `0x11000`, `0x11400`, `0x11800`, `0x11c00`, `0x12000`, and `0x12400`.

Dependencies are entirely compile-time: downstream C code includes this header to refer to hardware registers symbolically. Its integration role is ABI-like hardware mapping for the AMD GPU driver; correctness depends on the numeric constants matching the ASIC register specification.

Risks/study notes:

- Do not “deduplicate” same-offset macros; shared offsets encode different bitfields in one register.
- Mistyped values can redirect MMIO/config access to unrelated hardware state.
- The chunk is generated-looking and highly regular, so manual edits are risky.
- This is only an offset header; field masks/shifts and actual read/write behavior are not visible here.
- `DEV1_EPF1_0` is incomplete in this chunk, so its full capability set cannot be concluded from the provided text.

### Chunk 3: `chunk-815f915b0796-00003-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h`

This chunk is a generated-style AMDGPU ASIC register offset header for NBIO 7.11.0. It exposes C preprocessor constants mapping PCIe/NBIO register names to register offsets plus paired `_BASE_IDX` values. The visible region is entirely declarative: no functions, structs, conditionals, or executable logic.

Purpose: provide symbolic register addresses for AMD GPU NBIO/BIF PCIe configuration blocks so driver code can use names such as `regBIF_CFG_DEV2_EPF0_0_DEVICE_CNTL` instead of hard-coded offsets.

Important visible configuration:

- All visible `_BASE_IDX` values are `5`, indicating these registers are accessed through the same register base index in the AMD register access layer.
- Address blocks are documented by comments with hardware block names and physical-looking base addresses, for example:
  - `nbio_nbif0_bif_cfg_dev2_rc_bifcfgdecp`, base `0x10102000`
  - `nbio_nbif0_bif_cfg_dev2_epf0_bifcfgdecp`, base `0x10150000`
  - repeated endpoint-function blocks `EPF1` through `EPF6`
  - `nbio_nbif0_rcc_ep_dev0_RCCPORTDEC`, base `0x10131000`
- Register groups model PCI/PCIe config space: vendor/device IDs, command/status, BARs, ROM BAR, capability pointers, PM/PCIe/MSI/MSI-X capabilities, advanced error reporting, ACS, PASID, ARI, DPA, power budget, lane equalization, 16GT PHY, margining, and RTR data.
- Many symbols intentionally share the same numeric offset because they refer to fields within the same config dword, e.g. `VENDOR_ID` and `DEVICE_ID`, `COMMAND` and `STATUS`, or `DEVICE_CNTL` and `DEVICE_STATUS`.

Dependencies: this header depends only on the C preprocessor and the surrounding AMDGPU register-access conventions. Consumers are expected to combine these offsets and base indices with register read/write macros defined elsewhere; this chunk does not show those consumers.

Integration role: this is ABI/binary-tooling-relevant hardware metadata. Driver code, diagnostics, tracing, or generated register dump tools can include it to address exact NBIO PCIe config registers for device 2 root-complex and endpoint-function instances. The repeated EPF blocks suggest multi-function endpoint support with predictable offset spacing: `EPF0` starts at `0x14000`, `EPF1` at `0x14400`, continuing by `0x400`.

Risks and gotchas:

- Manual edits are high risk: a wrong offset or `_BASE_IDX` can make the driver read/write the wrong hardware register.
- Duplicate offsets are normal and should not be “deduplicated”; they represent different fields in the same register word.
- This is a partial chunk, so include guards, license text, generator metadata, and later/earlier register blocks are not visible.
- Names encode hardware topology; renaming symbols would break source compatibility with code expecting AMD’s generated register naming scheme.
- Some capabilities are present only in certain blocks in the visible chunk, so absence in one block should not be generalized beyond this partial view.

Study notes: read this as a register map, not hand-authored logic. Track patterns by address block first, then by PCIe capability area. For investigations, verify both the symbolic offset and `_BASE_IDX`, and be careful with same-offset symbols because field masks/shifts likely live in companion headers outside this chunk.

### Chunk 4: `chunk-815f915b0796-00004-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_11_0_offset.h`

This chunk is the tail of an AMDGPU ASIC register offset header for NBIO 7.11.0. It contains C preprocessor constants mapping symbolic register names to MMIO/register-index offsets plus companion `*_BASE_IDX` values. There is no executable logic, only ABI/hardware-facing register address metadata consumed by driver code elsewhere.

Important symbol groups visible:

- `regRCC_EP_DEV*`, `regRCC_DWN_DEV*`, `regRCC_DWNP_DEV*`: PCIe endpoint/downstream/downstream-port control/status offsets for devices 0-2, including scratch, control, config, bus control, interrupt control/status, RX/TX control, error control, link speed, LTR, PME, and DPA power allocation registers.
- `regHARD_RST_CTRL`, `regSELF_SOFT_RST`, `regDEV*_PF*_FLR_RST_CTRL`, `regBIF_*_INTR_*`, `reg*_D3HOTD0_RST_CTRL`: BIF reset, FLR, D-state, power, and interrupt status/mask registers.
- `regBIFC_*`, `regNBIF_*`, `regSMN_MST_*`: NBIF/BIF miscellaneous control, DMA attribute override, PASID status, performance counters, power gating, timeout detection, self-ring/vector, virtual wire, and clock/power-management controls.
- `regSION_*`: SION arbitration/credit/time-slot configuration for client lanes `CL0`-`CL2`.
- `regBIFL_RAS_*`: RAS central/leaf control and status registers.
- `regBIF_BX*_*`, `regBIF_BX_PF*_*`: BIF BX instance/PF register windows, including PCIe indirect access registers, BIOS scratch registers, MMIO CAM remap tables, reset/interrupt controls, BACO controls, HDP flush/invalidate controls, mailbox buffers, ring buffer pointers, doorbell aperture, and transaction-pending registers.
- `regGDC*_*`: GDC doorbell range/status and ATDMA/fence/misc controls for multiple GDC regions.

Dependencies and integration role:

- The file is intended for inclusion by AMDGPU kernel driver code that needs stable symbolic names for NBIO register offsets.
- It likely pairs with separate mask/shift headers for bitfield definitions; this chunk only supplies offsets and base index selectors.
- The `addressBlock` comments document hardware blocks and base addresses, while the actual macros provide the register indices used by access helpers.
- `*_BASE_IDX` values are part of the register access ABI: most are `5`, but some regions use `0`, `1`, `2`, or `3`, so callers must preserve the matching base index.

Risks and cautions:

- Several symbolic registers intentionally alias the same offset, especially DPA latency/control/substate allocation entries such as `*_DPA_LATENCY_INDICATOR`, `*_DPA_CNTL`, and `*_DPA_SUBSTATE_PWR_ALLOC_*`. Treat these as field views over shared registers, not duplicate mistakes unless checked against hardware specs.
- Some visible macros lack a nearby `*_BASE_IDX`, for example `regBIF_DMA_MP4_ERR_LOG`, `regBIF_PASID_ERR_LOG`, and `regBIF_BX_PF*_BIF_ATOMIC_ERR_LOG`; code using them may need special handling or definitions from another chunk/header.
- The chunk begins mid-file and ends with `#endif`; include guards and earlier register blocks are not visible here.
- Numeric ranges vary widely: low indexed offsets, `0x8dxx`/`0xe8xx` windows, large GDC offsets like `0x4f0ae7`, and `0x2ffc....` remapped windows. Manual edits are high risk because small offset/base-index mistakes can break hardware access.

Study notes:

- Read this as generated hardware register metadata, not hand-authored driver logic.
- The repeated `addressBlock` patterns show multiple instances of similar hardware blocks: RCC endpoint/downstream blocks, BX instances, PF-specific views, and GDC instances.
- When tracing driver usage, search for the exact `reg...` macro name and check whether access goes through indexed-register helpers that consume `*_BASE_IDX`.
- For compiler or tooling study, this file is useful as a large macro-heavy header: it stresses preprocessing, symbol lookup, include handling, and integer literal preservation, but has no control flow or type-level behavior.
