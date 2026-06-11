# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`
Chunk count: 16

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h/chunk-d869ce80a5db-00001-of-00016_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h/chunk-d869ce80a5db-00002-of-00016_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h/chunk-d869ce80a5db-00003-of-00016_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h/chunk-d869ce80a5db-00004-of-00016_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h/chunk-d869ce80a5db-00005-of-00016_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h/chunk-d869ce80a5db-00006-of-00016_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h/chunk-d869ce80a5db-00007-of-00016_research.md` |
| 8 | 1835008-2097152 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h/chunk-d869ce80a5db-00008-of-00016_research.md` |
| 9 | 2097152-2359296 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h/chunk-d869ce80a5db-00009-of-00016_research.md` |
| 10 | 2359296-2621440 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h/chunk-d869ce80a5db-00010-of-00016_research.md` |
| 11 | 2621440-2883584 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h/chunk-d869ce80a5db-00011-of-00016_research.md` |
| 12 | 2883584-3145728 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h/chunk-d869ce80a5db-00012-of-00016_research.md` |
| 13 | 3145728-3407872 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h/chunk-d869ce80a5db-00013-of-00016_research.md` |
| 14 | 3407872-3670016 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h/chunk-d869ce80a5db-00014-of-00016_research.md` |
| 15 | 3670016-3932160 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h/chunk-d869ce80a5db-00015-of-00016_research.md` |
| 16 | 3932160-4105806 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h/chunk-d869ce80a5db-00016-of-00016_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-d869ce80a5db-00001-of-00016`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`

This chunk is a generated-style AMDGPU register bitfield mask header for NBIO 7.9.0. It defines `*_SHIFT` and `*_MASK` preprocessor constants for fields inside NBIO/BIF/RCC/GDC registers. There are no functions, structs, includes, or executable logic in the visible region; its role is compile-time metadata for register read/modify/write code elsewhere.

Important symbol families include `BIF_BX0_*`, `RCC_DWN_DEV0_0_*`, `RCC_DWNP_DEV0_0_*`, `RCC_EP_DEV0_0_*`, `RCC_DEV0_0_*`, `RCC_STRAP0_*`, `BIF_BX_PF0_*`, `RCC_DEV0_EPF0_*`, and `GDC0_*`. The naming convention encodes register block, register name, field name, then whether the macro is a shift or mask, e.g. `BIF_BX0_BUS_CNTL__ZERO_BE_WR_EN__SHIFT` and `BIF_BX0_BUS_CNTL__ZERO_BE_WR_EN_MASK`. Most fields are 32-bit register masks with `L` suffix constants.

The visible address blocks cover PCIe index/data access, BIOS/SBIOS/driver/firmware scratch registers, MMIO CAM remapping, PCIe downstream/upstream/endpoint controls, error reporting, link speed straps through Gen5, interrupt status/control, doorbell controls, HDP flush/coherency, BACO power controls, SR-IOV/IOV-related registers, PCIe straps, MSI-X vectors, mailbox buffers/control, partition capability/status registers, and GDC A2S traffic/VC mapping controls. Several registers are full-width data fields, while others expose narrow controls such as interrupt enables, link training, ASPM/LTR behavior, BAR aperture sizing, PASID/ATS/SR-IOV support, ACS/AER capabilities, and PCIe lane equalization settings.

Dependencies are implicit: this header is meant to be included by AMDGPU kernel driver code alongside companion register offset headers, likely using standard register helper macros that combine `MASK` and `SHIFT` to set or extract fields. The file itself depends only on the C preprocessor and the include guard `_nbio_7_9_0_SH_MASK_HEADER`.

Integration role is hardware ABI-facing rather than algorithmic. These constants must match the NBIO 7.9.0 register specification exactly; driver code using them will program PCIe, virtualization, interrupt, mailbox, doorbell, partitioning, and power-management behavior. Incorrect masks or shifts can silently alter unrelated hardware bits, which is especially risky for reset, SR-IOV, BAR sizing, BACO, interrupt, and PCIe error-reporting fields.

Risks visible in this chunk include high macro volume with no type safety, repeated patterned definitions that are easy to copy incorrectly, reserved/comment-only registers with no field macros, and fields whose names indicate destructive or security-relevant behavior such as write-disable, invalid SR-IOV access logging, doorbell aperture enable, atomic error handling, and register protection disable. The chunk ends mid-definition at `GDC0_A2S_CNTL_SW2`, so this is only a partial view and the closing include guard is not visible.

Study notes: read this as a register map, not hand-written driver logic. Track groups by `addressBlock` comments, then map individual `MASK`/`SHIFT` pairs to the register operations that consume them. Pay special attention to multi-bit masks where the shift is required before comparing or assigning values, and to one-bit status/clear pairs where writing the mask may acknowledge or clear hardware state.

### Chunk 2: `chunk-d869ce80a5db-00002-of-00016`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`

This chunk is a mid-file slice of an AMD NBIO register bitfield header. It contains only preprocessor constants, mainly `__SHIFT` and `__MASK` macros, for programming and decoding MMIO/config-space registers. The visible content splits into two broad domains: `GDC0_*` internal NBIO/GDC control registers, then a large `BIF_CFG_DEV0_EPF0_*` PCIe endpoint configuration/capability block.

**Purpose**
- Encode bit positions and masks for low-level hardware register access.
- Support driver code that composes register values with shifts/masks rather than hardcoded literals.
- Expose both internal fabric/arbitration/power-gating controls and PCIe capability structures for the device endpoint.

**Important symbols / configuration visible here**
- `GDC0_A2S_*`, `GDC0_S2A_*`, `GDC0_ATDMA_*`, `GDC0_A2S_TAG_ALLOC_*`, `GDC0_A2S_MISC_CNTL`: arbitration, tag allocation, VC behavior, response reordering, and DMA/request scheduling knobs.
- `GDC0_NGDC_MGCG_CTRL`, `GDC0_NGDC_PG_MISC_CTRL`, `GDC0_NGDC_PGMST_CTRL`, `GDC0_NGDC_PGSLV_CTRL`: clock gating and power-gating control fields.
- `BIF_CFG_DEV0_EPF0_VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, BARs, ROM, interrupt fields: standard PCI config header layout.
- PCIe capability macros: `..._PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, plus `*_CAP2/*_CNTL2/*_STATUS2`.
- MSI/MSI-X: `..._MSI_*`, `..._MSIX_*`.
- Advanced error reporting: `..._PCIE_UNCORR_ERR_*`, `..._PCIE_CORR_ERR_*`, `..._PCIE_ADV_ERR_CAP_CNTL`, header log and TLP prefix log registers.
- Virtual channel / arbitration: `..._PCIE_VC_*`.
- Modern PCIe extended capabilities: ATS, PASID, PRI/page request, ACS, ARI, multicast, LTR, SR-IOV, DLF, 16GT/32GT link/equalization, margining.
- GPU IOV vendor-specific capability: `PCIE_VENDOR_SPECIFIC_*_GPUIOV_*`, including interrupt enables/status, PF FLR trigger, HVVM mailbox state, per-VF framebuffer allocation, scheduler offsets, and P2P-over-XGMI enable bits.

**Dependencies / integration role**
- This header is not executable logic; it is consumed by low-level AMD GPU/NBIO code that reads/writes registers.
- The macros assume companion register address definitions exist elsewhere; this chunk provides field encoding only.
- PCIe capability naming mirrors spec structures, so code using this header likely treats many of these registers as config-space or extended-capability words rather than ordinary device-local MMIO.

**Risks**
- No type safety: callers must manually apply mask/shift rules correctly.
- Repetition-heavy lane/VF definitions make copy/paste or wrong-symbol usage easy.
- Many `RESERVED` fields are exposed; writing them incorrectly could be dangerous.
- The chunk starts mid-definition and ends with a truncated macro, so this excerpt alone is not self-sufficient.
- Capability-heavy sections mix standard PCIe, AMD vendor-specific, and virtualization controls; misprogramming could affect enumeration, error reporting, SR-IOV, or VF resource partitioning.

**Study notes**
- Read macros as `REGISTER__FIELD__SHIFT/MASK`; the pair defines extract/insert mechanics.
- The `BIF_CFG_DEV0_EPF0_*` block is best understood by grouping into PCI header, standard PCIe capability, extended capabilities, then AMD GPUIOV VSEC.
- The GPUIOV area is the most product-specific part of this slice: mailbox handshakes, per-VF FB allocation, and scheduler offset tables are likely central to virtualization support.
- Because this is a generated-style register header, semantic intent usually has to be recovered from the register names and any calling code, not from this file itself.

### Chunk 3: `chunk-d869ce80a5db-00003-of-00016`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for NBIO 7.9.0. It defines C preprocessor constants for register field shifts and masks, not executable logic. The visible region covers PCIe/vendor-specific GPU IOV fields, endpoint function 1 PCI configuration fields, and root-complex PCIe configuration fields.

Important symbol families:

- `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_UVD*SCH_DW*` and `...GFX*SCH_DW*`: full 32-bit data-word fields, all using shift `0x0` and mask `0xFFFFFFFFL`.
- `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_ENGA_*_INTR_ENABLE/STATUS` and `...ENGB_*`: packed interrupt enable/status bits for engine groups. Each engine has four bits: command complete, self-recovered hang, FLR-needed hang, and VM busy transition. The visible `ENGA_A0_7` and `ENGB_B0_7` occupy all 32 bits; `ENGB_B8_15` visibly defines B8-B11 only in this chunk.
- `BIF_CFG_DEV0_EPF1_*`: endpoint function 1 PCI config-space fields: vendor/device IDs, command/status, BARs, ROM base, capabilities, MSI/MSI-X, AER, ACS, PASID, ARI, DPA, power budget, and PCIe link/device controls.
- `BIF_CFG_DEV0_RC0_*`: root-complex / bridge-oriented PCIe config-space fields: command/status, bus numbering, I/O and memory windows, bridge controls, PM capability, PCIe link/device/slot/root controls, MSI, etc.

Dependencies are purely textual: users include this header and combine these constants with register access helpers elsewhere. The naming convention encodes register name, field name, and whether the constant is a `__SHIFT` or `_MASK`. This file likely pairs with an address header containing actual register offsets; this chunk only exposes bit layouts.

Integration role: this header is ABI/binary-tooling-relevant because these masks describe hardware-visible register layouts. Driver code can use them to safely extract or update fields such as PCI command bits, FLR initiation, MSI/MSI-X state, AER status/masks/severity, ACS/PASID/ARI controls, BAR sizing, and GPU IOV interrupt state.

Risks and caveats:

- This is a partial chunk; include guards, provenance comments, register addresses, and later definitions are not visible.
- The constants use `L` suffixes. On normal kernel targets this is fine, but consumers outside kernel-style C should preserve unsigned-width assumptions when manipulating high bits like `0x80000000L`.
- Many fields mirror PCI/PCIe spec layouts, but some names are AMD/NBIO-specific. Do not rename or normalize them casually; downstream code may depend on exact macro names.
- Some visible comment headers have no following definitions in this slice, e.g. `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_ENGA_A8_15_INTR_ENABLE/STATUS`, so absence here should not be treated as absence in the full file.

Study notes:

- Treat this as generated hardware metadata: review by patterns and field groups rather than line-by-line behavior.
- For field extraction, expected usage is `(value & FIELD_MASK) >> FIELD_SHIFT`; for setting, shift first and mask before ORing into the register value.
- The `BIF_CFG_DEV0_EPF1_*` and `BIF_CFG_DEV0_RC0_*` sections are structurally similar but differ in endpoint vs bridge/root-port semantics, for example EPF1 has `INITIATE_FLR`, while RC0 has bridge/root/slot controls.
- The interrupt groups show a repeating 4-bit stride per engine, useful for table-driven decoding if tooling consumes this header.

### Chunk 4: `chunk-d869ce80a5db-00004-of-00016`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`

This chunk is a partial view of an AMDGPU NBIO 7.9.0 register bitfield header. It defines C preprocessor `#define` constants for register field shifts and masks, not executable logic. The visible content maps PCI/PCIe configuration-space fields for `BIF_CFG_DEV0_RC0_*` and then starts a new address block, `aid_nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`, defining `BIF_CFG_DEV0_EPF0_0_*` fields.

Important symbols are uniformly named as:

- `...__FIELD__SHIFT`
- `...__FIELD_MASK`

The visible registers cover MSI/MSI-X, vendor-specific capabilities, virtual channels, device serial numbers, advanced error reporting, root error status, PCIe lane equalization, ACS, DLF, 16GT/32GT link state, lane margining, standard PCI config header fields, BAR sizing/control, power budgeting, DPA, ATS, PRI/page request, PASID, multicast, LTR, ARI, and SR-IOV.

There are many repeated per-lane definitions for lanes `0..15`, especially for 8GT equalization, 16GT equalization, and margining control/status. These are hardware ABI constants: callers use the masks and shifts to extract or compose register values read from or written to PCIe/NBIO hardware.

Dependencies are implicit: this header depends only on the C preprocessor and on surrounding AMDGPU register access code using the same naming convention. No functions, structs, includes, or conditional compilation are visible in this chunk.

Integration role: this file is likely included by AMDGPU NBIO/PCIe management code alongside matching register-offset headers. The constants allow code to avoid hard-coded bit positions when programming GPU PCIe capabilities, error reporting, link training/equalization, interrupts, BARs, virtualization features, and address-translation features.

Risks:

- The chunk begins mid-token with `FFFCL`, so this is not a complete file view.
- Any incorrect mask or shift can silently corrupt hardware configuration.
- `L`-suffixed masks rely on expected integer widths; callers should avoid sign/width surprises when combining with 32-bit register values.
- Repeated lane macros are highly mechanical, so generator errors or copy/paste drift would be hard to spot manually.
- Reserved fields such as `LINK_CAP_16GT__RESERVED` are exposed as full-width masks; code should avoid treating reserved bits as safe writable controls.

Study notes: read this as a register map, not as driver logic. The main pattern is PCIe capability layout encoded into macros. For analysis, group symbols by capability block, then verify uses against matching register offsets and accessors elsewhere rather than trying to infer behavior from this header alone.

### Chunk 5: `chunk-d869ce80a5db-00005-of-00016`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`

Partial generated AMD NBIO 7.9.0 register bitfield header. This chunk defines `#define` constants for register field shifts and masks, mostly for PCIe configuration space exposed through BIF/NBIO blocks.

Purpose: provide symbolic bit positions for low-level AMDGPU register access code. The visible macros cover EPF0 SR-IOV and GPU IOV vendor-specific capability fields, then transition into EPF1 standard PCI/PCIe configuration fields.

Important symbol groups:
- `BIF_CFG_DEV0_EPF0_0_PCIE_SRIOV_*`: SR-IOV VF stride, VF device ID, supported/system page sizes, VF BAR base addresses, migration state array offset.
- `BIF_CFG_DEV0_EPF0_0_*_ENH_CAP_LIST`: enhanced capability list headers with common `CAP_ID`, `CAP_VER`, `NEXT_PTR` fields.
- `DATA_LINK_FEATURE_*`, `LINK_*_16GT`, `LINK_*_32GT`: PCIe data link feature capability/status and Gen4/Gen5-style link equalization, modified TS, precoding, and no-equalization bits.
- Per-lane `LANE_0` through `LANE_15` equalization and margining control/status fields. The margining fields repeat receiver number, margin type, usage model, and payload masks.
- `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*`: GPU IOV VSEC fields, mailbox interrupt enable/status, reset control, HVVM mailbox dwords, context, framebuffer accounting, region and P2P-over-XGMI enablement.
- `*_VF0_FB` through `*_VF30_FB`: per-VF framebuffer size/offset fields packed as low/high 16-bit halves.
- `*_OFFSETS*`: scheduler offset fields for VCN and GFX scheduler regions.
- `*_UVDnSCH_DWm` and `*_GFXnSCH_DWm`: full 32-bit scheduler dword payload fields.
- `ENGA_*` and `ENGB_*` interrupt enable/status groups: command complete, hang self-recovered, hang needs FLR, and VM busy transition bits packed per engine.
- EPF1 block starts at `addressBlock: aid_nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`, defining standard PCI config fields: vendor/device IDs, command/status, revision/class, BARs, ROM BAR, capability pointers, PM capability, PCIe capability, MSI/MSI-X, vendor-specific capability, and AER uncorrectable error status/mask.

Dependencies are purely preprocessor-level. The header does not include code, types, functions, or register addresses in this chunk; consumers must combine these masks/shifts with corresponding register address macros and MMIO/config-space read/write helpers elsewhere.

Integration role: this is ABI/binary-tooling-relevant hardware interface data. Driver code can use `FIELD_GET`, `FIELD_PREP`, or local AMD register macros against these constants to inspect or program PCIe, SR-IOV, GPU virtualization, mailbox, interrupt, link training, and error reporting state.

Risks:
- The chunk starts mid-token (`EV0_EPF0_0_PCIE_SRIOV_VF_STRIDE`) and ends mid-macro (`PCIE_UNCORR_ERR_M`), so file boundaries and complete surrounding definitions are unavailable.
- Many repeated generated macros are easy to misuse by copying the wrong lane/VF/engine index.
- Several names contain doubled suffixes like `__DLP_ERR_MASK_MASK`, because the field itself is named `*_MASK`; this is expected generated style but can confuse review/search.
- Masks use `L` literals; consumers should ensure register values are treated with the intended unsigned width when shifting or complementing.
- No semantic values/enums are visible, only bit layouts, so interpreting field meanings requires external PCIe/AMD documentation or nearby driver code.

Study notes: read this as a hardware register schema, not hand-authored logic. The recurring pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; related registers usually share identical layouts across lanes, VFs, or engines. For analysis, group by capability block first, then by repeated index ranges.

### Chunk 6: `chunk-d869ce80a5db-00006-of-00016`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`

This chunk is a partial view of an AMDGPU NBIO 7.9.0 register field mask header. It contains preprocessor constants for register bit shifts and masks, mostly for PCIe/NBIO configuration, error reporting, link control, power management, and MSI-X table fields. There is no executable logic here; the file provides symbolic bitfield definitions used by driver code that reads, writes, masks, or composes hardware register values.

Important symbols are grouped by commented register or address block names. The visible chunk includes `BIF_CFG_DEV0_EPF1_0_PCIE_*` definitions for PCIe AER-style uncorrectable/correctable error status, masks, severity, advanced error capabilities, TLP header logs, TLP prefix logs, BAR enhancement capabilities, power budget, DPA, ACS, PASID, and ARI capability/control fields. It also includes `RCC_DEV0_1_*`, `RCC_EP_DEV0_1_*`, `RCC_DWN_DEV0_1_*`, and `RCC_DWNP_DEV0_1_*` fields for root/endpoint/downstream PCIe behavior such as error reporting disables, hidden register decode enables for Gen2-Gen5, link-down handling, LTR control, requester ID fields, FLR behavior, speed straps, and payload/read-request sizing.

The `RCC_PFC_AMDGFX_*` block defines latency tolerance reporting, PME restore, sticky AER restore fields, TLP header/prefix restore storage, and auxiliary power override fields. The large `PCIEMSIX_VECT<n>_*` sequence defines repeated MSI-X vector table fields: low/high message address, message data, and vector control mask bit. In the visible range, vectors `0` through `162` begin, with a uniform four-register pattern per vector. `*_ADDR_LO__MSG_ADDR_LO_MASK` uses `0xFFFFFFFCL`, reflecting the low address alignment bits excluded from the message address field.

Dependencies are purely textual C preprocessor dependencies: consumers must include this header and pair these masks/shifts with the corresponding register address definitions from related AMD ASIC register headers. The constants assume 32-bit register layout conventions and are intended to be used with standard bitfield operations such as mask, shift, clear/set, and register read-modify-write. The `L` suffix on constants makes them long integer literals; callers should still use appropriately sized unsigned types when composing MMIO values.

Integration role: this header is ABI/binary-tooling-relevant because incorrect masks or shifts would cause the driver to program wrong hardware bits. It is likely consumed by AMDGPU NBIO/PCIe initialization, error handling, power management, virtualization/IOMMU-related feature setup, and interrupt/MSI-X programming paths. The file itself does not define register addresses in this chunk, only field encodings.

Risks: the chunk starts mid-definition (`ASK__TLP_PREFIX_BLOCKED_ERR_MASK_MASK`), so the surrounding register context for that first line is unavailable. Many definitions are generated and repetitive; manual edits risk off-by-one vector numbering, mismatched shift/mask pairs, or copying endpoint fields into downstream/root-port blocks with subtly different names. Several fields disable or ignore PCIe errors (`ERR_REPORTING_DIS`, `RX_IGNORE_*`, completion timeout disables), so misuse in driver code could hide serious hardware/PCIe faults. MSI-X vector definitions are especially sensitive because address/data/control fields directly affect interrupt delivery.

Study notes: read these names as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. A typical field value is extracted with `(reg & FIELD_MASK) >> FIELD_SHIFT`; a value is written by clearing `FIELD_MASK` and OR-ing `(value << FIELD_SHIFT) & FIELD_MASK`. The address block comments are the best local map of functional areas: BIF config space capabilities first, RCC root/endpoint/downstream control next, PFC restore/power fields, then USB-labeled MSI-X table vector fields.

### Chunk 7: `chunk-d869ce80a5db-00007-of-00016`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`

This chunk is a generated AMDGPU NBIO 7.9.0 register bitfield header. It provides `#define` constants for register field shifts and masks, not executable logic. Consumers use these macros to compose, extract, or update memory-mapped hardware register values for PCIe/MSI-X, reset, strap, doorbell, and SR-IOV-related NBIO blocks.

Important symbol groups visible here:

- `PCIEMSIX_VECT162` through `PCIEMSIX_VECT255`: MSI-X table vector fields. Each vector has `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL` fields. `ADDR_LO` uses `MSG_ADDR_LO` at shift `0x2` with mask `0xFFFFFFFC`, reflecting alignment of MSI-X message addresses. `CONTROL` exposes `MASK_BIT`.
- `PCIEMSIX_PBA_0` through `PCIEMSIX_PBA_7`: pending-bit array registers with full-width `MSIX_PENDING_BITS`.
- `SUM_INDEX`, `SUM_DATA`, `SUM_INDEX_HI`: indirect access-style register fields for the `bif_swus_SUMDEC` block.
- `RCC_STRAP1_RCC_DEV0_PORT_STRAP*`: dense PCIe root/port strap definitions for device IDs, subsystem IDs, ARI/ACS/AER, MSI/MSI-X, payload/link width, link speeds up to Gen5, power management, atomic ops, ATS/PASID, DOE, reset timings, alternate protocol metadata, and error behavior.
- `RCC_STRAP1_RCC_BIF_STRAP*`: broader BIF strap controls, including Gen3/Gen4/Gen5 disable/kill bits, ROM/VGA/memory aperture pins, SWUS aperture settings, DLF/marginal features, reset/link behavior, timer fields, and PHY 16GT/32GT enable bits.
- `RCC_STRAP1_RCC_DEV0_EPF0_STRAP*` and `EPF1_STRAP*`: endpoint function strap fields for PF0/PF1 capabilities, SR-IOV, BAR sizing, MSI/MSI-X, PASID/ATS, FLR, PME, interrupt pin, subsystem/vendor IDs, class code, VF counts, reset timing, GPUIOV VSEC metadata, and aperture configuration.
- `HARD_RST_CTRL`, `SELF_SOFT_RST`, `SELF_SOFT_RST_2`, `BIF_GFX_DRV_VPU_RST`, `DEV0_PF*_FLR_RST_CTRL`, `DEV0_PF*_D3HOTD0_RST_CTRL`: reset control masks for hard reset, soft reset, PF/VF reset domains, strap reload, core reset, link reset, and FLR/D3hot-to-D0 behavior.
- `BIF_*_INTR_STS` and `BIF_*_INTR_MASK`: interrupt status and mask fields for link reset, driver reset, PF FLR, D3hot/D0, power, and PF D-state events.
- `DOORBELL0_CTRL_ENTRY_0` through `DOORBELL0_CTRL_ENTRY_20`: repeated doorbell range offset, range size, and fence enable fields.
- `AID*_VF*_BASE_ADDR`, `AID*_XCC*_VF*_BASE_ADDR`, `AID0_NBIF/ATHUB/IH/HDP_VF*_BASE_ADDR`: SR-IOV/VF base address mapping fields for AID/XCC and related GPU blocks. The chunk ends mid-definition at `AID1_XCC0_VF5_BASE_ADDR`.

Dependencies are implicit C preprocessor usage only. This header likely pairs with an address header containing register offsets; this file supplies field shifts and masks. It has no includes, functions, types, or runtime dependencies in the visible chunk.

Integration role: AMDGPU NBIO code can include this header to avoid hard-coded bit positions when programming PCIe capabilities, virtual functions, doorbells, interrupt masks, reset flows, and strap-derived configuration. Because these constants represent hardware ABI/register layout, exact values are compatibility-critical.

Risks and cautions:

- Manual edits are high risk; masks and shifts must match the ASIC register specification exactly.
- Repeated generated patterns make copy/paste or generator errors hard to spot.
- Some fields have confusing names such as `*_MASK_MASK` where the field name itself ends in `MASK`; this is intentional macro naming, not necessarily a typo.
- Several comments name registers without visible fields for `RCC_DEV1_PORT_STRAP*` and `RCC_DEV2_PORT_STRAP*`; this chunk does not show whether they are intentionally empty or defined elsewhere.
- The source chunk is partial and begins/ends inside the file, so include guards, license, offset definitions, and later VF mappings are not visible.

Study notes: treat this file as register-layout data. Useful review strategies are checking mask/shift consistency, verifying repeated vector/doorbell/VF patterns, and comparing generated fields against the authoritative NBIO 7.9.0 register database rather than reasoning from driver behavior alone.

### Chunk 8: `chunk-d869ce80a5db-00008-of-00016`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`

This chunk is a generated-style AMDGPU register bitfield header for NBIO 7.9.0. It defines `#define` constants for register field shifts and masks, used by driver code to compose, extract, or update MMIO/SMN/PCIe register values without hard-coded bit positions.

Important symbol groups visible here:

- AID/VF/PF base address fields: `AID*_VF*_BASE_ADDR`, `AID*_XCC*_VF*_BASE_ADDR`, `AID*_PF_BASE_ADDR`. Most are 16-bit masks, with notable wider masks like `AID0_XCC0_VF6_BASE_ADDR_MASK` and `AID0_XCC0_VF7_BASE_ADDR_MASK` at `0x0001FFFFL`.
- RRMT and partitioning: `NBIF_RRMT_CNTL` exposes `PARTITION_MODE`, `AID_DIE_ID`, `RRMT_ENABLE`, and invalid-address high bits.
- Doorbell and interrupt controls: `BIFC_DOORBELL_ACCESS_EN_*`, `BIF_BX1_BIF_DOORBELL_CNTL`, `BIF_BX1_BIF_DOORBELL_INT_CNTL`, `BIF_BX1_INTERRUPT_CNTL`, and `BIF_SELFRING_*` configure doorbell access, monitoring, interrupt status/clear/disable, and interrupt vector IDs.
- PCIe/RCC controls: `RCC_DWN_*`, `RCC_DWNP_*`, `RCC_EP_*`, and `RCC_DEV*` groups cover endpoint/downstream PCIe error reporting, link speed straps through Gen5, LTR/PME/DPA, requester IDs, AER header-log timeout bits, hidden config decoding, and RX ignore/error behavior.
- DMA, BME, PASID, atomic, and attribute controls: `BIFC_DMA_ATTR_OVERRIDE_*`, `BIFC_DMA_ATTR_CNTL2_DEV0`, `BIFC_BME_ERR_LOG_*`, `BIF_ATOMIC_ERR_LOG_DEV0_F*`, `BIF_PASID_ERR_*`, and `BIFC_PASID_CHECK_DIS`.
- SMN/SDP/GMI control: `SMN_MST_*`, `BIFC_SDP_CNTL_*`, `NBIF_*_VWR_*`, `BIF_GMI_WRR_WEIGHT*`, pool-credit allocation registers, and A2S control/tag/mapping registers.
- Power management and low-power behavior: `NBIF_PGMST_CTRL`, `NBIF_PGSLV_CTRL`, `NBIF_PG_MISC_CTRL`, `NBIF_MGCG_CTRL_LCLK`, `NBIF_DS_CTRL_LCLK`, `BIFC_EARLY_WAKEUP_CNTL`, `BIF_BX1_BACO_CNTL`, and BACO exit timers.
- Indexed access and scratch/register windows: `BIF_BX1_PCIE_INDEX/DATA`, `BIF_BX_PF1_MM_INDEX/DATA`, BIOS/SBIOS/driver/FW scratch registers, GFX MMIO CAM entries, and NBIF GFX address LUT entries.

Dependencies are purely preprocessor-level: this header contributes constants and does not include functions, types, or direct code execution in the visible chunk. It is expected to be included alongside address headers and AMDGPU register access helpers that know how to read/write the corresponding registers.

Integration role: this file is ABI/hardware-interface critical. The masks and shifts encode the hardware register contract for NBIO blocks, SR-IOV PF/VF routing, PCIe endpoint/downstream behavior, power management, interrupts, doorbells, and address remapping. Driver logic elsewhere likely uses these names with read-modify-write helpers, so correctness depends on exact bit positions.

Risks:

- A single incorrect mask or shift can silently program the wrong hardware field.
- Similar repeated groups for `F0`-`F7`, `VF0`-`VF7`, AID/XCC instances, and peer/LUT entries are easy to misuse by copy/paste.
- Some fields have masks narrower or wider than nearby peers; for example `AID0_XCC0_VF6/7` use `0x0001FFFFL` while most comparable base-address fields use `0x0000FFFFL`.
- Clear/status registers place status bits in low positions and clear bits in upper positions, so writing masks blindly can acknowledge or alter state unexpectedly.
- Register names containing `DIS`, `IGNORE`, `BYPASS`, or `OVERRIDE` often have inverted semantics and should be handled carefully in feature enablement code.

Study notes: treat this chunk as data, not behavior. The useful way to read it is by subsystem: SR-IOV base mapping, PCIe/AER/LTR/DPA, doorbell/interrupts, power gating/BACO, SMN/SDP/GMI flow control, and indexed MMIO/scratch windows. When tracing usage, search for the register prefix rather than individual field suffixes, because code usually combines address macros from another header with these `__SHIFT` and `__MASK` constants.

### Chunk 9: `chunk-d869ce80a5db-00009-of-00016`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for NBIO 7.9.0. It defines `#define` constants for register field shifts and masks, used by driver code to compose, extract, or test hardware MMIO register values. The view is partial: it begins mid-register near `BIF_BX1_NBIF_GFX_ADDR_LUT_14` and ends mid-definition in `NB_SPARE2`.

Important symbol groups visible:

- `BIF_BX1_*`: VF enable/status controls for register writes, doorbells, and frame-buffer access across `VF0` through `VF30`; HDP flush remap controls; BIF ring-buffer control/base/read/write pointer fields; mailbox index and MP1 interrupt control; pad controls; VCN GPUIOV config sizing.
- `BIF_BX_PF1_*`: PF1 BIF status/error logging, doorbell GPA aperture base/control, HDP coherency flush controls, GPU HDP flush request/done bits for CP/SDMA/reserved engines, transaction pending, GFX address LUT bypass, PF mailbox message buffers/control/interrupts, VMHV mailbox, and partition compute/memory capability/status fields.
- `RCC_STRAP2_RCC_*`: strap-derived PCIe/BIF capability and configuration fields, including Gen3/Gen4/Gen5 disable/kill flags, link reset behavior, SWUS, ECRC, DLF, PHY speed enablement, power break/deglitch, endpoint/root-port PCIe capability straps, AER/ACS/ARI/ATS/PASID/SRIOV/MSI/MSI-X/FLR/PME settings, IDs, BAR aperture sizing, class code, and reset timing.
- `S2A_DOORBELL_ENTRY_0_CTRL` through `_15_CTRL`: repeated doorbell port controls with enable, AWID, fence, range offset/size, 64-bit support disable, range-offset deduction, and high address nibble fields. `S2A_DOORBELL_COMMON_CTRL_REG` adds a common fence-once trigger disable bit.
- `GDC1_*`: GDC A2S/S2A transaction mapping, static VC routing, tag allocation, response reorder controls, WRR weights, SHUB register protection, NBIF doorbell status, clock/power gating, early wakeup, and PG master/slave controls.
- `XCC_DOORBELL_FENCE`: per-XCC doorbell fence bits plus CP/remote-client sent and clear-pending status/control fields.
- `SHUB_*`: PF FLR reset, link reset, hard/soft reset enables, and SDP-port reset bits.
- `HST_CLK*`, `DMA_CLK*`, `NIC400_*`: syshub/direct clock reset behavior, QoS override, WRR weights, NIC400 outstanding transaction, rate/flow-control, latency, and QoS range fields.
- `NB_*`: visible northbridge scratch/control/spare register masks.

Dependencies are purely preprocessor-level: this header exports numeric constants and does not include code, types, functions, or local includes in the visible chunk. It depends on consumers using the AMDGPU register-access conventions consistently, typically pairing `__SHIFT` and `_MASK` symbols with register definitions from companion offset headers.

Integration role: this file is hardware ABI-adjacent. The masks encode exact bit layouts for NBIO/GDC/RCC strap/SR-IOV/doorbell/reset/QoS registers, so higher-level AMDGPU code can avoid hard-coded magic numbers when programming PCIe, virtualization, mailbox, reset, and coherency-flush behavior.

Risks:

- Many fields are security- and isolation-relevant, especially VF register-write, doorbell, frame-buffer, SR-IOV, ATS/PASID, ACS, BAR sizing, and VF protection bits. Incorrect masks could expose host or PF resources to VFs.
- Reset and FLR-related masks affect device recovery and virtualization reset semantics; wrong bit use can hang hardware or leave stale state.
- Repeated generated patterns are easy to misuse by copy/paste, especially PF vs VF, port number, EPF function, and `_REQ` vs `_DONE` register pairs.
- Some visible names appear typo-prone or vendor-generated as-is, such as `CHANGE_STATUE`, `RMOTE_CP_SENT`, and `CHICKEN`; consumers must use the exact macro names.
- The chunk is partial and ends mid-`NB_SPARE2`; do not assume completeness for this header from this view alone.

Study notes: treat the file as a register-field map, not business logic. Read symbols by prefix hierarchy: block/register/field, then pair `__SHIFT` with `_MASK`. For multi-bit fields, mask width gives the valid encoded range; for one-bit flags, shift and mask are equivalent forms for setting/testing. Repeated families such as `VF0..VF30`, `S2A_DOORBELL_ENTRY_N`, and `NIC400_2_ASIB_N` suggest table-driven use in nearby driver code, but that usage is not visible in this chunk.

### Chunk 10: `chunk-d869ce80a5db-00010-of-00016`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`

This chunk is a generated-style AMDGPU register bitfield header for NBIO 7.9.0. It defines C preprocessor constants for register field shifts and masks, used by driver code to compose, extract, and update hardware register values without hard-coded bit arithmetic.

Important symbols are grouped by register comment names. Visible groups include NB/NBIO configuration (`NB_REVID`, `NB_BUS_NUM_CNTL`, `NB_MMIOBASE`, DRAM/TOM registers), interrupt/status routing (`SW_NMI_CNTL`, `SW_SMI_CNTL`, `SW_SCI_CNTL`, `SW_GIC_SPI_CNTL`, `APML_SW_STATUS`), PCIe/VDM controls (`PCIE_VDM_NODE0_CTRL4`, `PCIE_VDM_CNTL2/3`), crossbar stall controls for ports 0-5, PSP/SMU MMIO base controls, trap request/response machinery, southbridge PCI bridge fields, MCA SMN interrupt fields, and RAS parity/error status registers.

The file has no functions or runtime logic. Its “configuration” is encoded entirely as `#define` constants such as `FOO__BAR__SHIFT` and `FOO__BAR_MASK`. Many fields are full-width `0xFFFFFFFFL`; others encode packed subfields, for example `TRAP_REQUEST3` contains VC, block level, chain, IO, password/pass-through, and unit ID fields. Repeated trap blocks `TRAP0` through `TRAP15` share the same layout: enable/control, address low/high, command, and corresponding masks.

Dependencies are implicit: consumers must include this header alongside the matching NBIO register address header for this ASIC generation. The constants depend on the C preprocessor and integer literal semantics; masks use `L` suffixes and are intended for 32-bit register operations.

Integration role is ABI/binary-tooling-relevant because these values describe the hardware register ABI. Any incorrect shift or mask changes the actual bits written to GPU/NBIO hardware. The file likely feeds AMDGPU low-level MMIO, RAS, PCIe, SMU/PSP, interrupt, and diagnostic paths.

Risks: the chunk starts and ends mid-file, so surrounding include guards, generated metadata, address definitions, and later parity groups are not visible. Repetitive generated names make copy/paste or generator drift hard to audit manually. Several status/log registers expose one macro per bit, increasing the chance that consumers should prefer register-wide masks when handling whole bitmaps. Lock and enable fields such as `PSP_MMIO_LOCK`, `SMU_MMIO_LOCK`, trap controls, and parity injection controls are sensitive because wrong writes may affect firmware access, diagnostics, or error injection.

Study notes: read these macros as a hardware bitfield map, not hand-authored driver logic. Patterns matter: `*_SHIFT` gives the right shift count; `*_MASK` gives the already-positioned mask. For updates, callers usually clear with the mask, shift the new value by `SHIFT`, then mask it before OR-ing. Pay special attention to omitted numbering in visible groups, such as device remap skipping `PBr9` and parity groups jumping from `GRP7` to `GRP10`; do not assume contiguous register availability from this partial chunk.

### Chunk 11: `chunk-d869ce80a5db-00011-of-00016`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO 7.9.0 register bitfield mask/shift header. The visible content defines C preprocessor constants for RAS/parity error status, parity counters, severity controls, scratch registers, and action controls. It contains no functions or types, only `#define` macros mapping register fields to bit shifts and masks.

Important visible symbol families:

- `PARITY_ERROR_STATUS_UNCORR_GRP14` through `GRP16`: 32 one-bit `ParityErrDetected_IdN` fields per group, with shifts `0x0` through `0x1f` and masks `0x00000001L` through `0x80000000L`.
- `PARITY_ERROR_STATUS_CORR_GRP0` through `GRP7`, `GRP10` through `GRP17`: same 32-bit-per-group corrected parity status layout.
- `PARITY_COUNTER_CORR_GRP*` and `PARITY_COUNTER_UCP_GRP*`: expose `ThresholdCounter` at bits `0:15` via `0x0000FFFFL`, plus `ResetEn` at bit `31` via `0x80000000L`.
- `PARITY_ERROR_STATUS_UCP_GRP0` through at least `GRP12`: same 32 individual parity-detected bits, likely for UCP-class parity status.
- `MISC_SEVERITY_CONTROL`: severity fields `ErrEventErrSev` at bits `4:5` and `PcieParityErrSev` at bits `6:7`.
- `MISC_RAS_CONTROL`: control bits for NMI/SCI/SMI, sync flood, interrupt/link-disable outputs, and sideband/link behavior.
- `RAS_SCRATCH_0` / `RAS_SCRATCH_1`: full 32-bit scratch fields.
- `*_ACTION_CONTROL`: repeated action-control layout for error classes such as `ErrEvent`, `ParitySerr`, `ParityFatal`, `ParityNonFatal`, `ParityCorr`, and PCIe port A/B fatal/nonfatal/corrected/parity/SERR events. These share fields `APML_ERR_En`, `IntrGenSel`, `LinkDis_En`, and `SyncFlood_En`.

Dependencies are implicit: this header is meant to be included by AMDGPU NBIO/RAS/PCIe handling code that already knows the corresponding register addresses, likely from a companion offset header. The macros provide ABI-relevant hardware bit encodings used when reading, masking, testing, or composing MMIO register values.

Integration role: code using this header can avoid hard-coded bit constants while decoding parity status registers, configuring corrected-error counters, setting severity policy, and choosing hardware responses such as interrupt generation, link disable, sync flood, APML reporting, SCI/SMI/NMI signaling, or scratch-register storage.

Risks and caveats:

- The chunk starts mid-definition (`TUS_UNCORR_GRP14...`) and ends truncated at `#defin`, so the surrounding header guard, earlier groups, later PCIe action-control macros, and includes are not visible.
- The macro volume is highly repetitive; copy-generation mistakes would be hard to spot manually. Missing groups are visible in numbering, e.g. corrected/UCP groups jump from `GRP7` to `GRP10`, but this may match hardware rather than an omission.
- All masks use `L` suffix; consumers should ensure arithmetic is performed in an unsigned-width-safe way when manipulating bit 31.
- These constants encode hardware contracts. Any mismatch with silicon documentation or register offsets would cause silent misconfiguration or incorrect RAS reporting.

Study notes: read these macros as register schema, not algorithmic code. The dominant pattern is “one error source per bit” for status registers, plus compact control registers where fields are shared across many event classes. For compiler or binary-tooling study, this file is useful as an example of generated C macro metadata that downstream code expands at compile time into immediate constants for MMIO bit operations.

### Chunk 12: `chunk-d869ce80a5db-00012-of-00016`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for NBIO 7.9.0. It defines `#define` constants for register field shifts and masks, not executable logic. The visible content covers PCIe/NBIO error action controls, poison/syncflood/APML status/control, devind steering, RC SMN indirect access fields, IOMMU L2 cache/control/perf registers, IOAPIC feature bits, and BIF root-complex PCI/PCIe config-space fields.

Important symbol patterns:
- Every field is represented as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- Many PCIe port action-control registers share the same layout: `APML_ERR_En`, `IntrGenSel`, `LinkDis_En`, `SyncFlood_En` at bits `0`, `1:2`, `3`, `4`.
- Poison/error handling registers include `POISON_ACTION_CONTROL`, `INTERNAL_POISON_STATUS`, `EGRESS_POISON_STATUS_LO/HI`, masks, severity registers, `APML_STATUS`, `APML_CONTROL`, and `APML_TRIGGER`.
- IOMMU L2 blocks define perf counters, cache controls, invalidation controls, clock/power gating, page-size controls, command processor controls, table-walker controls, credit controls, PPR control, and parity error enables.
- BIF root-complex config symbols mirror PCI/PCIe config structures: vendor/device IDs, command/status, BARs, bridge windows, PM capability, PCIe capability, device/link/slot/root controls, MSI, VSEC, VC, serial number, AER, TLP header/prefix logs, secondary PCIe capability, and per-lane equalization controls.

Dependencies are purely textual/preprocessor-level. Consumers need the corresponding register address header or accessors elsewhere; this file only provides field positions and masks. Integration is likely through AMDGPU register read-modify-write helpers that combine these masks/shifts with register offsets from companion `*_d.h`-style headers.

Risks:
- The chunk starts mid-token (`e PCIE0PortBExtNonFatal...`), so the first visible line is not reliable as complete source context.
- Manual edits are risky because these values encode hardware ABI/register contracts.
- Mask suffixes use `L`; consumers should avoid type-width assumptions when combining with wider expressions.
- Repeated layouts make copy/paste mistakes hard to spot, especially across ports A-G, `PCIE0` vs `NBIF1`, and status/mask/severity register triplets.
- Reserved fields are exposed for some registers; driver code should avoid writing non-documented/reserved bits unless required by validated hardware programming sequences.

Study notes:
- Treat this as hardware documentation embedded in C macros.
- For any register operation, pair `*_MASK` with `*_SHIFT` and preserve unrelated bits.
- The visible chunk groups naturally by `// addressBlock:` comments; those comments are useful anchors for mapping symbols to hardware blocks.
- The BIF config-space section follows PCIe capability ordering closely, making PCIe spec knowledge useful when reading driver code that consumes these fields.

### Chunk 13: `chunk-d869ce80a5db-00013-of-00016`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`

Partial header chunk defining AMD NBIO 7.9.0 register bitfield macros. It contains only C preprocessor constants: `__SHIFT` values and `_MASK` values for extracting or composing fields in PCIe/NBIO configuration registers. No functions, structs, includes, or executable logic are visible.

Important symbol groups visible:

- Root complex / device 0 PCIe capability fields: ACS capability/control, Data Link Feature capability/status, 16GT PHY/link status, per-lane 16GT equalization control for lanes 0-15, margining capability/status, per-lane margining control/status for lanes 0-15, and 32GT link capability/control/status.
- SR-IOV-like virtual function config blocks under address comments:
  - `aid_nbio_nbif0_bif_cfg_dev0_epf0_vf0_bifcfgdecp`
  - `aid_nbio_nbif0_bif_cfg_dev0_epf0_vf1_bifcfgdecp`
  - `aid_nbio_nbif0_bif_cfg_dev0_epf0_vf2_bifcfgdecp`
- For each visible VF block, the macros mirror PCI/PCIe config-space fields: vendor/device ID, command/status, class/revision, BARs, ROM BAR, capability pointer, PCIe capability, device/link caps and controls, MSI/MSI-X, vendor-specific enhanced capability, AER status/mask/severity/header logs, ATS, and ARI.

Dependencies are implicit: consumers must combine these masks with register addresses from elsewhere and with kernel register access helpers. This chunk provides hardware ABI constants rather than standalone behavior. The naming convention encodes register, field, and operation, for example `BIF_CFG_DEV0_EPF0_VF1_DEVICE_CNTL__MAX_PAYLOAD_SIZE_MASK`.

Integration role: this file is part of AMDGPU ASIC register metadata. Driver code can use these constants to read, modify, and write NBIO/PCIe configuration fields without hard-coding bit positions. Because the fields map PCIe capabilities, they are relevant to link training, equalization, AER error handling, MSI/MSI-X interrupt setup, ATS/ARI virtualization features, and VF PCI config emulation or access.

Risks and cautions:

- This is a hardware contract: incorrect masks or shifts can silently corrupt PCIe config fields.
- Many VF0/VF1/VF2 definitions are mechanically repeated; copy/paste or generator errors would be hard to spot by inspection.
- Several masks cover reserved or full-width fields, such as `0xFFFFFFFFL`; callers must still respect register access width and read-modify-write rules.
- The chunk starts and ends mid-file, so include guards, generation metadata, adjacent register address definitions, and later VF2 fields are not visible.
- Reserved fields and status bits should not be written blindly; many PCIe status registers use write-one-to-clear semantics, but that behavior is not documented in this chunk.

Study notes: treat this header as generated register-schema material. The useful way to read it is by capability block: ACS for peer-to-peer and access control, DLF for data-link feature negotiation, 16GT/32GT for link equalization state, margining for per-lane signal diagnostics, AER for PCIe error reporting, MSI/MSI-X for interrupts, ATS/ARI for virtualization/IOMMU-related features.

### Chunk 14: `chunk-d869ce80a5db-00014-of-00016`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`

This chunk is a partial view of a generated AMDGPU NBIO 7.9.0 register shift/mask header. It contains only preprocessor constants, no functions or executable logic. The visible definitions describe PCI/PCIe configuration-space bitfields for virtual functions under `BIF_CFG_DEV0_EPF0`, mainly `VF3`, `VF4`, and the start of `VF5`, with the tail of `VF2` at the beginning.

Important symbols follow the pattern:

- `BIF_CFG_DEV0_EPF0_VF<N>_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF0_VF<N>_<REGISTER>__<FIELD>_MASK`

The constants encode bit positions and masks for standard PCI/PCIe capability areas: vendor/device IDs, command/status, revision/class codes, BARs, ROM base, capability pointers, PCIe device/link capabilities and controls, MSI/MSI-X layout, vendor-specific enhanced capabilities, AER status/mask/severity registers, ATS, and ARI.

Dependencies are implicit rather than textual in this chunk. Consumers are expected to include this header and use these macros with AMDGPU register access helpers elsewhere. The header itself depends only on the C preprocessor and integer literal compatibility; all masks use `L` suffixes and many represent 16-bit or 32-bit register fields.

Integration role: this file acts as ABI-like hardware documentation for the driver. It gives stable symbolic names for raw register fields so NBIO/GPU code can compose, extract, or test bitfields without embedding numeric constants. The repeated VF blocks suggest SR-IOV virtual-function PCI config-space handling, where each VF exposes nearly identical PCIe capability layouts.

Risks and caveats:

- This chunk starts mid-definition (`0x07FFL`) and ends mid-line at `#`, so it is not a complete parseable view.
- The file appears generated and highly repetitive; manual edits would be risky because a single incorrect mask/shift can silently corrupt hardware programming.
- VF3/VF4/VF5 definitions are mostly duplicated with only the VF index changed, so copy/paste or generator errors are hard to spot by inspection.
- Some masks are narrower than the containing literal width, while others are full `0xFFFFFFFFL`; consumers must use the corresponding register width correctly.
- Field names such as `*_MASK_MASK` are mechanically generated and easy to confuse with status/control fields.

Study notes: read each macro name from left to right: block/device/function, register, field, then whether it is a shift or mask. The AER groups are especially important: `PCIE_UNCORR_ERR_STATUS`, `PCIE_UNCORR_ERR_MASK`, and `PCIE_UNCORR_ERR_SEVERITY` share identical bit positions but different meanings. MSI-X table/PBA entries split BAR indicator bits from offset bits using low 3-bit BIR masks and `0xFFFFFFF8L` offsets. ATS and ARI capability/control definitions expose address translation and alternative routing controls for virtual functions.

### Chunk 15: `chunk-d869ce80a5db-00015-of-00016`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`

This chunk is a generated register-field mask header for AMD NBIO 7.9.0. It contains only preprocessor constants, not executable logic, and serves as the bitfield contract between DRM/AMDGPU register-access code and hardware. The visible portion is dominated by SR-IOV virtual-function register definitions: PCIe config/capability space for `VF6` and `VF7`, then AMD-specific BIF/RCC blocks for `VF0`-`VF3` (with `VF3` cut off mid-block).

Important symbol patterns:
- Naming is uniform: `REG__FIELD__SHIFT` and `REG__FIELD__MASK`.
- `addressBlock:` comments segment hardware register namespaces such as `...vf6_bifcfgdecp`, `...vf0_BIFPFVFDEC1`, `...vf0_SYSPFVFDEC`, `...vf0_BIFDEC2`.
- Standard PCIe capability groups are fully represented for `VF6`/`VF7`: `COMMAND`, `STATUS`, `PCIE_CAP`, `DEVICE_CAP/CNTL/STATUS`, `LINK_CAP/CNTL/STATUS`, `DEVICE_CAP2/CNTL2`, `MSI`, `MSIX`, AER (`PCIE_UNCORR_ERR_*`, `PCIE_CORR_ERR_*`, `PCIE_ADV_ERR_CAP_CNTL`), ATS, and ARI.
- AMD/SR-IOV-specific blocks include `BIF_BME_STATUS`, `BIF_ATOMIC_ERR_LOG`, doorbell GPA aperture base/control, HDP flush request/done registers, mailbox transport/interrupt registers, indexed MMIO access (`MM_INDEX`, `MM_DATA`, `MM_INDEX_HI`), RCC VF error logging, and per-VF GFX MSI-X vector programming.

Dependencies and integration role:
- This header has no local dependencies in the chunk beyond the C preprocessor, but it is clearly intended to pair with matching register-address headers and low-level MMIO/config-space access helpers elsewhere in the driver.
- The PCIe macros expose hardware-visible configuration and capability layout for SR-IOV VFs, so they matter for ABI-stable interactions with the device/firmware.
- The BIF/RCC macros support VF runtime operations beyond plain config space: doorbell aperture setup, cache/HDP flush coordination, VF-host mailbox signaling, MSI-X vector programming, and fault/status inspection.

Risks and maintenance concerns:
- The file is highly repetitive across VFs; the main hazard is using the right field name with the wrong VF prefix. There is no type safety or deduplication.
- Because these are raw masks/shifts, correctness depends entirely on caller discipline when composing and extracting fields.
- The header looks auto-generated; edits should be treated carefully because divergence from the generation source would be hard to audit.
- The chunk begins with a malformed-looking `define ...` line missing `#`, but since this is a partial chunk, that could be an artifact of chunking rather than the source file itself.
- The visible content ends mid-definition at `VF3`, so coverage of later VFs or trailing blocks cannot be inferred.

Study notes:
- Read the file as a register schema, not algorithmic code.
- The most semantically important families in this chunk are: PCIe/AER/ATS/ARI capability layouts for `VF6`/`VF7`, and BIF/RCC operational registers for `VF0`-`VF2`.
- For later code tracing, the best anchors are distinctive registers such as `...DOORBELL_SELFRING_GPA_APER_CNTL`, `...GPU_HDP_FLUSH_REQ/DONE`, `...MAILBOX_CONTROL`, `...RCC_IOV_FUNC_IDENTIFIER`, and `...GFXMSIX_VECT[0-3]_*`, since those usually correspond to concrete VF enablement and interrupt paths.

### Chunk 16: `chunk-d869ce80a5db-00016-of-00016`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_9_0_sh_mask.h`

This chunk is the tail of a generated AMD NBIO 7.9.0 register shift/mask header. It contains C preprocessor constants for bit positions and masks of NBIF/BIF/RCC registers, focused on SR-IOV virtual functions `VF3` through `VF7`. The file ends with `#endif`, so this is the final chunk of the header.

Important symbols are all `#define`s of the form `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. They describe register fields for:
- BIF status/error handling: `BIF_BME_STATUS`, `BIF_ATOMIC_ERR_LOG`, `BIF_TRANS_PENDING`.
- Doorbell aperture programming: `DOORBELL_SELFRING_GPA_APER_BASE_HIGH`, `_LOW`, `_CNTL`.
- HDP coherency controls: `HDP_REG_COHERENCY_FLUSH_CNTL`, `HDP_MEM_COHERENCY_FLUSH_CNTL`, flush-only and invalidate-only variants.
- GPU HDP flush request/done bitmaps: `GPU_HDP_FLUSH_REQ` and `GPU_HDP_FLUSH_DONE`, with bits for `CP0` through `CP9`, `SDMA0`, `SDMA1`, and reserved engines through bit 31.
- Mailbox transport/receive buffers and controls: `MAILBOX_MSGBUF_TRN_DW0..3`, `MAILBOX_MSGBUF_RCV_DW0..3`, `MAILBOX_CONTROL`, `MAILBOX_INT_CNTL`, `BIF_VMHV_MAILBOX`.
- Indirect MMIO access: `MM_INDEX`, `MM_DATA`, `MM_INDEX_HI`.
- RCC SR-IOV/doorbell/configuration state: `RCC_ERR_LOG`, `RCC_DOORBELL_APER_EN`, `RCC_CONFIG_MEMSIZE`, `RCC_CONFIG_RESERVED`, `RCC_IOV_FUNC_IDENTIFIER`.
- MSI-X table/PBA fields for graphics vectors 0 through 3: `GFXMSIX_VECT*_ADDR_LO`, `_ADDR_HI`, `_MSG_DATA`, `_CONTROL`, and `GFXMSIX_PBA`.

The visible content is highly repetitive across `VF3`, `VF4`, `VF5`, `VF6`, and `VF7`, with identical field layouts under VF-specific macro prefixes. This is important for integration: driver code can select the right per-VF register definition while using the same bit semantics. The comments identify address blocks such as `aid_nbio_nbif0_bif_bx_dev0_epf0_vf*_BIFPFVFDEC1`, `SYSPFVFDEC`, `aid_nbio_nbif0_rcc_dev0_epf0_vf*_BIFPFVFDEC1`, and `BIFDEC2`, tying groups of masks to hardware register blocks.

Dependencies are implicit: this header provides constants consumed by AMDGPU kernel driver code that reads/writes MMIO registers. It does not include functions, structs, includes, or runtime logic in the visible chunk. The constants depend on hardware register definitions being correct; the `L` suffix makes masks long integer constants, typical for generated ASIC headers.

Risks are mostly ABI/hardware-interface risks rather than C logic risks. Any incorrect shift or mask would cause writes to the wrong hardware bit, potentially breaking SR-IOV VF isolation, doorbell mapping, MSI-X interrupt delivery, mailbox signaling, or cache flush synchronization. The chunk begins mid-token (`ine BIF_BX...`), so the first visible line is truncated by the chunk boundary and should not be treated as complete source context. The extensive copy pattern also means mechanical generation errors could affect multiple VFs consistently.

Study notes: read these macros as a register schema, not implementation. For each field, the `__SHIFT` value gives the bit offset and the `_MASK` gives the occupied bits. Full-width data fields use `0xFFFFFFFFL`; single-bit flags use masks like `0x00000001L`; control/clear bits often appear at high positions such as `0x10` through `0x13`. The HDP flush request/done registers are 32-bit engine bitmaps, while mailbox and MSI-X groups encode communication and interrupt state for each virtual function.
