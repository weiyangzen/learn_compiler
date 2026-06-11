# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`
Chunk count: 20

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h/chunk-d830da72fb38-00001-of-00020_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h/chunk-d830da72fb38-00002-of-00020_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h/chunk-d830da72fb38-00003-of-00020_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h/chunk-d830da72fb38-00004-of-00020_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h/chunk-d830da72fb38-00005-of-00020_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h/chunk-d830da72fb38-00006-of-00020_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h/chunk-d830da72fb38-00007-of-00020_research.md` |
| 8 | 1835008-2097152 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h/chunk-d830da72fb38-00008-of-00020_research.md` |
| 9 | 2097152-2359296 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h/chunk-d830da72fb38-00009-of-00020_research.md` |
| 10 | 2359296-2621440 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h/chunk-d830da72fb38-00010-of-00020_research.md` |
| 11 | 2621440-2883584 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h/chunk-d830da72fb38-00011-of-00020_research.md` |
| 12 | 2883584-3145728 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h/chunk-d830da72fb38-00012-of-00020_research.md` |
| 13 | 3145728-3407872 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h/chunk-d830da72fb38-00013-of-00020_research.md` |
| 14 | 3407872-3670016 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h/chunk-d830da72fb38-00014-of-00020_research.md` |
| 15 | 3670016-3932160 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h/chunk-d830da72fb38-00015-of-00020_research.md` |
| 16 | 3932160-4194304 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h/chunk-d830da72fb38-00016-of-00020_research.md` |
| 17 | 4194304-4456448 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h/chunk-d830da72fb38-00017-of-00020_research.md` |
| 18 | 4456448-4718592 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h/chunk-d830da72fb38-00018-of-00020_research.md` |
| 19 | 4718592-4980736 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h/chunk-d830da72fb38-00019-of-00020_research.md` |
| 20 | 4980736-5179756 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h/chunk-d830da72fb38-00020-of-00020_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-d830da72fb38-00001-of-00020`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`

This chunk is an AMDGPU hardware register bitfield header for NBIO 7.4. It defines preprocessor constants for register field shifts and masks, not executable logic. The visible content covers PCI/PCIe configuration-space style registers for at least two address blocks: `nbio_pcie0_pswuscfg0_cfgdecp` and the beginning of `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`.

Important symbols follow a generated naming convention: `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. Examples include `PSWUSCFG0_COMMAND__BUS_MASTER_EN_MASK`, `PSWUSCFG0_LINK_STATUS__NEGOTIATED_LINK_WIDTH_MASK`, and `BIF_CFG_DEV0_EPF0_0_DEVICE_CNTL__INITIATE_FLR_MASK`. These constants are intended for read-modify-write operations, field extraction, and hardware capability/status decoding.

The first large block defines masks for a PCIe bridge/root-port-like configuration space: vendor/device IDs, command/status, class/revision fields, bridge bus numbering, I/O and memory base/limit windows, PM capability, PCIe capability, MSI, vendor-specific capabilities, virtual channel, device serial number, AER, ACS, multicast, LTR, ARI, L1 PM substate, ESM, data link feature, 16GT PHY/equalization, and lane margining controls/status for lanes 0-15. Many repeated lane macros encode identical layouts per lane.

The second visible block begins endpoint function configuration for `BIF_CFG_DEV0_EPF0_0_*`. It repeats standard PCI configuration fields and endpoint BAR-related definitions such as `BASE_ADDR_1` through `BASE_ADDR_6`, `ROM_BASE_ADDR`, MSI/PM/PCIe capability fields, and endpoint-specific PCIe controls. A visible difference from the `PSWUSCFG0` bridge control definitions is `BIF_CFG_DEV0_EPF0_0_DEVICE_CNTL__INITIATE_FLR_MASK`, while the earlier bridge-like `PSWUSCFG0_DEVICE_CNTL` uses `BRIDGE_CFG_RETRY_EN`.

Dependencies are purely preprocessor-level. The header has an include guard `_nbio_7_4_SH_MASK_HEADER` and depends on consumers combining these masks with register address definitions from companion `*_d.h` or offset headers, though those are not visible here. It does not include other headers in this chunk.

Integration role: AMDGPU NBIO and PCIe setup code can include this file to program ASIC-specific registers without hardcoded bit positions. Because this is ABI/binary-tooling-relevant hardware interface data, correctness of every mask and shift is critical: an incorrect value can change PCIe link control, power management, interrupt delivery, error reporting, reset, or address-window behavior.

Risks are mostly generated-header risks: duplicated layouts can hide copy/paste or generator errors, masks with `L` suffix depend on expected integer width in C expressions, and fields named `RESERVED` are still exposed as writable-looking masks. The chunk is also partial and ends mid-token at `#define BIF_CFG_DEV0_EPF0_0_DEVI`, so no conclusion should be drawn about the remainder of the file.

Study notes: read this as a hardware schema rather than normal C code. Group macros by register prefix, pair each `SHIFT` with its matching `MASK`, and compare bridge-oriented `PSWUSCFG0_*` fields with endpoint-oriented `BIF_CFG_DEV0_EPF0_0_*` fields when studying AMDGPU PCIe initialization paths.

### Chunk 2: `chunk-d830da72fb38-00002-of-00020`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for NBIO 7.4 PCIe/NBIF configuration space. It contains only preprocessor constants: `__SHIFT` values and corresponding `__MASK` values for extracting or composing register fields. There are no functions, types, includes, or executable logic visible in this chunk.

Important symbol families include `BIF_CFG_DEV0_EPF0_0_*` and the beginning of `BIF_CFG_DEV0_EPF1_0_*`. The EPF0 portion covers PCIe capability/control/status fields, MSI/MSI-X, vendor-specific enhanced capabilities, virtual channel resources, AER error reporting, resizable BARs, DPA, ACS, ATS, PRI/page request, PASID, multicast, LTR, ARI, SR-IOV, TPH, data link feature, 16GT link/equalization, lane margining, and GPU IOV vendor-specific registers. The EPF1 portion begins a parallel PCI configuration map with vendor/device IDs, command/status, BARs, PM capability, PCIe capability, link controls, and device capabilities.

Dependencies are implicit: this header is meant to be included by AMD DRM/NBIO code that performs register reads/writes and uses these constants with bit manipulation helpers. The naming convention encodes the register, field, and whether the value is a bit shift or mask. Consumers must pair the correct `*_SHIFT` with the matching `*_MASK`; the header itself provides no validation.

Its integration role is ABI/binary-tooling-relevant because these constants define the exact hardware register layout used by the kernel driver to configure PCIe features, virtualization, interrupts, power management, link training, error handling, and GPU IOV state. Incorrect values would cause writes to the wrong bits or misinterpret hardware status.

Risks are mostly maintenance and hardware-safety risks. The file is highly repetitive and likely generated, so manual edits are error-prone. Some fields represent control bits for FLR, SR-IOV enablement, mailbox signaling, ATS/PASID/PRI, ACS isolation, and error masks; misuse can affect virtualization isolation, DMA behavior, interrupt delivery, or PCIe link stability. The chunk starts mid-definition and ends mid-`DEVICE_CAP2` line, so this is only a partial view and should not be treated as a complete header.

Study notes: read this as a register map, not as normal program logic. Group by prefix first: EPF0 is the large primary function map visible here; EPF1 starts later with a similar PCI config-space layout. For each register, masks show field width and position, while shifts show the low bit. Repeated lane groups `LANE_0` through `LANE_15` and VF groups `VF0` through `VF30` indicate per-lane/per-virtual-function replicated hardware state.

### Chunk 3: `chunk-d830da72fb38-00003-of-00020`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO 7.4 register bitfield header. It defines `#define` constants for register field shifts and masks, mostly for PCI/PCIe configuration space and NBIF/BIF device functions. There is no executable logic here; consumers include this header to compose, extract, or test hardware register fields safely by symbolic name.

Important symbol families visible:

- `BIF_CFG_DEV0_EPF1_0_*`: endpoint/function PCIe capability fields, including Device Cap/Control/Status 2, Link Cap/Control/Status 2, MSI/MSI-X, VSEC, VC resources, serial number, AER, Resizable BAR, DPA, ACS, ATS, PRI/Page Request, PASID, multicast, LTR, ARI, SR-IOV, TPH, DLF, 16GT PHY/equalization, margining, and GPU IOV vendor-specific registers.
- `BIF_CFG_DEV0_SWDS0_*`: downstream switch/bridge-like PCI config fields, including vendor/device ID, command/status, class codes, BAR/base/limit registers, bridge control, power management, and PCIe capability fields.
- Every field follows the same convention: `...__FIELD__SHIFT` gives the bit position, and `...__FIELD_MASK` gives the already-positioned bit mask, usually with `L` integer suffix.

Dependencies are implicit C preprocessor use only. The file depends on consuming AMDGPU/NBIO code knowing the matching register addresses from sibling ASIC register headers; this chunk only exposes bit layouts, not register offsets or access helpers. It is ABI/binary-tooling relevant because these constants encode hardware-visible PCIe configuration layouts and must match silicon documentation exactly.

Integration role: this header is part of the AMD DRM ASIC register include tree. It lets NBIO, SR-IOV, GPU virtualization, reset, error-reporting, PCIe link training, and BAR management code refer to register fields without hard-coded numeric literals. The repeated `CAP_ID/CAP_VER/NEXT_PTR` patterns model PCIe enhanced capability headers, while `MSI`, `MSIX`, `AER`, `ACS`, `ATS`, `PASID`, and `SRIOV` blocks map standard PCIe capability structures. The `GPUIOV` vendor-specific block exposes virtualization controls, interrupt status/enable fields, HVVM mailbox bits, framebuffer allocation per VF, and scheduler context dwords.

Risks and maintenance concerns:

- This chunk starts mid-token and ends mid-define, so it is only a partial view of the source file.
- Off-by-one shifts or wrong masks would directly corrupt register programming or status decoding; generated headers like this should be treated as source-of-truth data, not manually edited casually.
- Many fields are repeated per lane, BAR, VF, and scheduler block. Mechanical edits are high-risk because a single copied mask with the wrong lane/VF name could silently misroute hardware control.
- Several fields expose virtualization controls (`SRIOV`, `GPUIOV`, mailbox, VF framebuffer allocation, P2P over XGMI). Incorrect use by consumers could affect isolation, reset behavior, interrupt routing, or guest-visible resources.
- Reserved masks are present and should be preserved by read-modify-write callers unless hardware documentation says otherwise.

Study notes: read this file as a register map, not as normal C logic. The useful mental model is `value = (raw & MASK) >> SHIFT` for reads and `(field << SHIFT) & MASK` for writes. Group names encode the hardware block and register path: `BIF_CFG_DEV0_EPF1_0` appears to describe endpoint function 1 configuration, while `BIF_CFG_DEV0_SWDS0` describes a downstream-switch-style configuration block. The most behaviorally important areas in this chunk are PCIe error reporting, link/equalization state, SR-IOV/GPU IOV virtualization, mailbox signaling, BAR sizing, and ACS/ATS/PASID/PRI address-translation capabilities.

### Chunk 4: `chunk-d830da72fb38-00004-of-00020`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`

Partial generated-style AMDGPU ASIC register mask header for NBIO 7.4 PCIe/BIF configuration space. This chunk defines preprocessor constants for bit shifts and masks, not executable logic. Consumers use these macros to extract, set, or test fields in memory-mapped/config-space register values.

Important symbol families visible here:

- `BIF_CFG_DEV0_SWDS0_*`: PCIe downstream/switch/device 0 configuration fields, including link control/status, slot capability/control/status, MSI, VSEC, virtual channel, AER, ACS, data link feature, 16GT PHY, lane equalization, and lane margining registers.
- `BIF_CFG_DEV0_EPF0_VF0_0_*`: endpoint function 0 virtual function 0 PCI config fields, covering standard PCI header registers, BARs, PCIe capabilities, MSI/MSI-X, VSEC, AER, ATS, and ARI.
- `BIF_CFG_DEV0_EPF0_VF1_0_*`: same pattern for virtual function 1, beginning with PCI header, PCIe capability, MSI/MSI-X, VSEC, and AER fields before the chunk truncates.

The file encodes PCI/PCIe ABI-relevant layouts: command/status bits, capability-list pointers, BAR masks, PCIe link speed/width fields, error-reporting bits, MSI/MSI-X table/PBA layout, ATS/ARI control, ACS controls, 8GT/16GT equalization, and per-lane margining/equalization controls. Most definitions follow a strict naming convention: `REGISTER__FIELD__SHIFT` gives the bit offset, and `REGISTER__FIELD_MASK` gives the field mask.

Dependencies are implicit C preprocessor use only. The macros are expected to be included by AMD DRM/NBIO code that already knows register addresses and access methods. This chunk provides masks for fields, but not register offsets, accessors, types, or synchronization rules.

Integration role: this header is a low-level hardware contract layer between AMDGPU driver code and NBIO/PCIe configuration registers. It likely pairs with adjacent offset headers or generated register-definition files. Correctness matters because higher-level driver code may use these constants for VF configuration, PCIe link management, interrupt setup, error handling, and SR-IOV/virtualization-related PCI capability exposure.

Risks and cautions:

- These constants mirror hardware/firmware register layouts; manual edits are high risk.
- Many repeated blocks differ only by target prefix such as `SWDS0`, `EPF0_VF0_0`, and `EPF0_VF1_0`; copy/paste or generation errors would be hard to detect by inspection.
- Several masks use full-width values like `0xFFFFFFFFL`; callers must preserve intended register width and avoid sign/width surprises when mixing with wider integer types.
- Reserved fields are explicitly maskable in places; writing reserved bits can be unsafe unless the surrounding driver code preserves existing values.
- The chunk starts and ends mid-file, so include guards, register offset definitions, and later VF1 AER fields are not visible here.

Study notes: read this as a generated register-field catalog rather than hand-authored logic. Group macros by prefix first, then by PCIe capability area. For behavior, search call sites for the exact macro names and inspect whether callers use read-modify-write helpers, mask/shift helpers, or raw bit operations.

### Chunk 5: `chunk-d830da72fb38-00005-of-00020`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`

This chunk is a generated-style AMD GPU NBIO register bitfield mask/shift header. It defines preprocessor constants for PCI/PCIe configuration-space fields under `BIF_CFG_DEV0_EPF0_VF*_0_*`, mainly for SR-IOV virtual functions `VF2`, `VF3`, `VF4`, and the beginning of `VF5`, with the tail of `VF1` visible at the start.

Important symbols are all `#define` constants pairing field shifts and masks, such as `...__FIELD__SHIFT` and `...__FIELD_MASK`. Covered register groups include PCI identity/configuration fields (`VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision/header/BIST), BARs and ROM base address, subsystem adapter ID, interrupt line/pin, PCIe capability registers, device/link capability/control/status registers, MSI/MSI-X capability layout, vendor-specific enhanced capability headers, advanced error reporting, ATS, and ARI.

The PCIe AER definitions are especially dense: uncorrectable error status/mask/severity fields include `DLP_ERR`, `SURPDN_ERR`, `CPL_TIMEOUT`, `UNSUPP_REQ_ERR`, `ACS_VIOLATION`, `ATOMICOP_EGRESS_BLOCKED`, and `TLP_PREFIX_BLOCKED_ERR`; correctable error fields include receive errors, bad TLP/DLLP, replay rollover/timeout, advisory nonfatal, internal correctable error, and header log overflow. Header and TLP prefix log registers expose full-width `0xFFFFFFFFL` masks.

Dependencies are purely textual C preprocessor usage. This file does not include functions, types, or runtime logic in the visible chunk. It is intended to be included by AMDGPU/NBIO code that reads, writes, or decodes hardware registers using matching register-address definitions from companion headers.

Its integration role is ABI/hardware-facing: these constants encode the exact bit layout expected by the NBIO 7.4 PCIe configuration block. Driver code can combine these masks with register access helpers to configure PCIe capabilities, AER behavior, ATS/ARI, MSI/MSI-X, link settings, and virtual-function configuration.

Risks are mostly correctness and maintainability risks typical of generated hardware headers. Any wrong shift or mask silently corrupts register programming or diagnostics. The repeated VF blocks are nearly identical, so manual edits are error-prone. The chunk begins and ends mid-file, including a truncated final symbol `BIF_CFG_DEV0_EPF0_VF5_0_LINK_CAP__PORT_NUM`, so this partial view cannot confirm include guards, generation metadata, complete VF5 coverage, or whether later blocks diverge.

Study notes: treat this as register metadata, not behavioral code. Compare names by prefix to identify the target virtual function and by suffix to identify the register field. The `SHIFT` value gives the low bit position; the `MASK` value gives the packed field mask. Many masks mirror PCIe specification layouts, but conclusions about actual device behavior require the companion address header and the driver call sites that consume these constants.

### Chunk 6: `chunk-d830da72fb38-00006-of-00020`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO register bitfield header. It defines C preprocessor constants for PCIe/BIF configuration-space register field shifts and masks for virtual functions under `DEV0_EPF0`, primarily `VF5`, full `VF6`, full `VF7`, and the beginning of `VF8`.

Important symbols are all `#define` macros in the pattern:

`BIF_CFG_DEV0_EPF0_VF<n>_0_<REGISTER>__<FIELD>__SHIFT`  
`BIF_CFG_DEV0_EPF0_VF<n>_0_<REGISTER>__<FIELD>_MASK`

Visible address blocks include:
- `nbio_nbif0_bif_cfg_dev0_epf0_vf6_bifcfgdecp`
- `nbio_nbif0_bif_cfg_dev0_epf0_vf7_bifcfgdecp`
- `nbio_nbif0_bif_cfg_dev0_epf0_vf8_bifcfgdecp`

Covered register groups include PCI config header fields, BARs, subsystem IDs, capability pointers, PCIe capability/device/link registers, MSI/MSI-X capability fields, vendor-specific extended capabilities, AER status/mask/severity/header-log fields, ATS, and ARI capability/control fields. Many definitions repeat identically across VFs, with only the `VF<n>` component changing.

Dependencies are purely preprocessor-level: this header exposes numeric constants and contains no functions, types, includes, or conditional compilation in the visible chunk. Integration is likely through AMDGPU/NBIO register access code that combines these masks and shifts with register offsets from companion headers, but no such consumer is visible here.

ABI and binary-tooling relevance is high because these constants encode hardware-visible bit layouts. Examples include PCIe link negotiation fields, FLR control, MSI/MSI-X layout, AER error bits, ATS enablement, and ARI function-group fields. Any incorrect mask or shift would cause register reads/writes to target the wrong hardware bits.

Risks:
- The chunk starts mid-definition (`BER__SHIFT 0x18`), so the first visible line is incomplete context.
- The repetitive generated structure makes copy/paste or generator errors hard to spot manually.
- Names such as `...PCIE_UNCORR_ERR_MASK__DLP_ERR_MASK_MASK` are syntactically awkward but appear intentional because the register and field both include `MASK`.
- Reserved fields are still exposed with full masks, so callers must know whether writing them is valid.
- VF8 is truncated in this chunk at `PCIE_CORR_ERR_STATUS__BAD_TLP_STATUS_MASK`, so its visible register coverage is incomplete.

Study notes: read these macros as a register map, not logic. For each field, extract with `(value & MASK) >> SHIFT`, and update with masked writes. Compare VF blocks structurally when auditing generator consistency, especially capability/control/status triplets such as AER, ATS, ARI, MSI, and link control/status.

### Chunk 7: `chunk-d830da72fb38-00007-of-00020`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`

This chunk is a generated-style register bitfield header for AMD NBIO 7.4 PCIe/BIF configuration space. It defines `__SHIFT` and `__MASK` macros for per-register fields, not executable logic. The visible slice covers the tail of VF8 and then repeated address blocks for VFs 9, 10, 11, and the start of 12, suggesting SR-IOV-style per-virtual-function PCI/PCIe config register layouts.

Important symbol pattern:
- `BIF_CFG_DEV0_EPF0_VF<n>_0_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF0_VF<n>_0_<REGISTER>__<FIELD>_MASK`
- `addressBlock:` comments such as `nbio_nbif0_bif_cfg_dev0_epf0_vf9_bifcfgdecp` delimit each VF’s config-space block.

Visible register groups are strongly PCIe-config oriented:
- Standard PCI config header fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, class codes, `HEADER`, `BIST`, BARs `BASE_ADDR_1..6`, subsystem IDs, ROM base, interrupt line/pin.
- PCIe capability structures: `PCIE_CAP`, `DEVICE_CAP/CNTL/STATUS`, `LINK_CAP/CNTL/STATUS`, `DEVICE_CAP2/CNTL2/STATUS2`, `LINK_CAP2/CNTL2/STATUS2`.
- Interrupt capabilities: MSI (`MSI_MSG_CNTL`, address/data/mask/pending) and MSI-X (`MSIX_MSG_CNTL`, `MSIX_TABLE`, `MSIX_PBA`).
- Advanced features/caps: ATS, ARI, vendor-specific enhanced capability, Advanced Error Reporting (`PCIE_UNCORR_ERR_*`, `PCIE_CORR_ERR_*`, `PCIE_ADV_ERR_CAP_CNTL`, header/prefix logs).
- Common field examples include enable bits, payload sizes, read request size, FLR initiation, ARI forwarding, ATS ATC enable, ECRC capability/enables, and AER severity/mask/status fields.

Dependencies and integration role:
- This header is only useful when paired with matching register-address definitions and code that reads/writes these config-space words; this file supplies bit positions and masks only.
- In the AMD DRM driver stack, these macros likely support low-level packing/unpacking of VF PCIe config registers for NBIO hardware programming, validation, reset, interrupt setup, and error handling.
- The repetition across VF indices indicates the hardware exposes nearly identical config-space schemas per VF, so driver code can parameterize on VF number while reusing field semantics.

Risks:
- Extremely repetitive macro sets make wrong-VF or wrong-register copy/paste mistakes easy in consumers.
- `SHIFT`/`MASK` pairs must be used consistently; mixing fields across similar blocks like `VF9` vs `VF10` would silently target the wrong bit positions.
- Reserved fields (`*_RESERVED_*`) are present and should not be written casually.
- The chunk is partial: VF8 starts mid-block, and VF12 ends mid-`DEVICE_CAP2`, so this view is incomplete and should not be treated as the full schema.

Study notes:
- Treat this as ABI/hardware contract data, not hand-authored business logic.
- The fastest way to read it is by grouping on capability families rather than individual macros: PCI header, PCIe core capability, MSI/MSI-X, AER, ATS, ARI.
- The naming scheme encodes hierarchy directly: device `DEV0`, endpoint `EPF0`, VF index, register name, field name, then shift/mask. This makes bulk grepping by VF or capability practical.

### Chunk 8: `chunk-d830da72fb38-00008-of-00020`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO 7.4 register bitfield header. It defines `_SHIFT` and `_MASK` macros for PCIe/BIF configuration-space registers, mostly for SR-IOV virtual functions `VF13`, `VF14`, and part of `VF15`, with the tail of `VF12` visible at the beginning.

Important symbols follow a strict pattern:

- `BIF_CFG_DEV0_EPF0_VF<N>_0_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF0_VF<N>_0_<REGISTER>__<FIELD>_MASK`

The visible register groups model standard PCI/PCIe configuration capabilities for each VF: vendor/device IDs, command/status, class/revision fields, BARs, subsystem IDs, ROM base, capability pointer, interrupt line/pin, PCIe capability registers, device/link capability/control/status, MSI/MSI-X, vendor-specific extended capability, AER, ATS, and ARI.

Notable configuration areas:

- PCI command/status bits: memory access, bus mastering, SERR, interrupt disable, parity/abort/error status.
- PCIe device/link control: payload size, read request size, FLR initiation, relaxed ordering, no-snoop, link retrain/disable, ASPM/PM controls.
- PCIe Gen3-style link status/control 2: target speed, equalization status, de-emphasis, compliance controls.
- MSI/MSI-X layout: capability list, message control, address/data registers, masks, pending bits, table/PBA BIR and offsets.
- AER fields: uncorrectable/correctable error status, masks, severity, ECRC controls, header/TLP prefix logs.
- ATS/ARI fields: ATC enable, STU, invalidate queue depth, ARI function group controls.

Dependencies are implicit: this header supplies constants consumed by AMDGPU/NBIO register-access code elsewhere. It does not include functions, types, or direct includes in the visible chunk; consumers are expected to combine these masks/shifts with register reads/writes.

Integration role: this is low-level ABI/hardware-description glue. The macros let driver code manipulate exact PCIe config-space bitfields for AMD NBIO virtual functions without hard-coded literals at call sites. The repeated VF blocks indicate the same PCIe config layout is replicated per SR-IOV VF.

Risks:

- The chunk begins and ends mid-file; the first and last visible lines are incomplete, so do not treat this slice as syntactically standalone.
- Macro names are extremely repetitive; copy/paste or generated-data mistakes could silently map a VF/register/field to the wrong bit.
- Mask width varies between 8, 16, and 32-bit fields but uses `L` constants uniformly; callers must preserve access width and not assume all masks represent full 32-bit registers.
- Reserved fields are explicitly masked in several registers; writing reserved bits from software would be risky unless surrounding code masks values carefully.
- AER, FLR, MSI/MSI-X, ATS, and ARI controls affect device isolation, interrupt delivery, and PCIe error handling, so misuse can cause device reset, lost interrupts, or broken VF behavior.

Study notes: read this as a register map, not business logic. The key skill is recognizing the naming convention and pairing every `_SHIFT` with its corresponding `_MASK`. For a given register update, isolate the field with `MASK`, shift values by `SHIFT`, and preserve unrelated bits. The VF13/VF14/VF15 blocks appear structurally identical in the visible range, which suggests generated duplication for multiple virtual functions.

### Chunk 9: `chunk-d830da72fb38-00009-of-00020`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`

Partial view of a generated AMDGPU NBIO 7.4 register bitfield header. This chunk defines C preprocessor macros for register field shifts and masks, organized by commented `addressBlock` groups. It contains no functions, structs, includes, or executable logic in the visible range.

Purpose: provide symbolic `_SHIFT` and `_MASK` constants used by AMD DRM driver code to compose, extract, and update NBIO/BIF/SYSHUB/GDC/SION hardware register fields without hard-coding bit positions.

Important visible symbol groups:
- PCIe capability/config fields for SR-IOV virtual functions, including ATS and ARI capability/control fields.
- Indirect MMIO access registers: `MM_INDEX`, `MM_DATA`, `MM_INDEX_HI`, `SYSHUB_INDEX`, `PCIE_INDEX`, `PCIE_DATA`.
- Scratch registers: `SBIOS_SCRATCH_*`, `BIOS_SCRATCH_*`, `BIF_SCRATCH*`, `SYSHUB_SCRATCH_*`.
- Interrupt/error controls: `BIF_RLC_INTR_CNTL`, `BIF_VCE_INTR_CNTL`, `BIF_UVD_INTR_CNTL`, `EP_PCIE_INT_CNTL`, `EP_PCIE_INT_STATUS`, `BIF_DOORBELL_INT_CNTL`, mailbox interrupt bits, RAS status/control fields.
- PCIe endpoint/downstream controls: `EP_PCIE_*`, `DN_PCIE_*`, `PCIE_*`, link speed straps, AER/error-reporting knobs, LTR, DPA, requester ID, RX/TX behavior.
- RCC/BIF virtualization and aperture controls: SR-IOV invalid access logging, doorbell aperture enable, XDMA bounds, peer framebuffer offsets, bus number capture/listing, GPUIOV config sizes.
- Doorbell and HDP flush machinery: doorbell ranges for SDMA/IH/MMSCH/ACV, fence enable bits, self-ring GPA aperture, `GPU_HDP_FLUSH_REQ/DONE`.
- Power/reset/clock controls: BACO control and timers, MGCG/deepsleep controls, hard/soft reset controls, PF/VF FLR reset bits.
- NIC400 and SION QoS/credit fields: outstanding transaction limits, rate/flow-control settings, read/write response/request burst targets and timeslots.

Dependencies and integration: visible code depends only on the C preprocessor. It is intended to be included by AMDGPU NBIO implementation code alongside matching register-address definitions, though those are not visible in this chunk. The macro naming convention encodes `REGISTER__FIELD_{SHIFT,MASK}`, enabling common register helper patterns such as mask/shift field updates.

Risks:
- This is hardware ABI data: incorrect masks or shifts can silently misprogram PCIe, power, reset, virtualization, interrupt, or RAS behavior.
- The chunk starts mid-definition and ends truncated at `GDCSOC_RAS_LEAF4_`, so include guards, provenance comments, and complete final macros are not visible.
- Many similarly named blocks repeat with prefixes like `EP_`, `DN_`, `GDC0_`, `SYSHUB_*_SOCCLK`, and `*_SHUBCLK`; using the wrong prefix can target a different functional block.
- Full-width masks such as `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` require care in typed arithmetic and logging, especially when combined with signed types.

Study notes: treat this file as a register map, not hand-written logic. Read by address block first, then by register family. For driver changes, verify the target ASIC block and register instance before reusing a macro with a similar name. Use masks together with their matching shifts; do not assume fields with the same name have identical placement across prefixed register variants.

### Chunk 10: `chunk-d830da72fb38-00010-of-00020`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`

This chunk is a partial view of an AMD GPU NBIO 7.4 register shift/mask header. It defines C preprocessor constants for extracting or setting bitfields in NBIO/BIF/PCIe-related hardware registers. There are no functions or types here, only `#define` symbols following the pattern:

`REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.

Important register groups visible:

- `GDCSOC_RAS_LEAF5_STATUS`, `GDCSOC_RAS_LEAF6_STATUS`, `GDCSHUB_RAS_CENTRAL_STATUS`: RAS/error status bits for received error events, poison/parity detection, generated/propagated error events, and egress stalls.
- `BIF_CFG_DEV0_SWDS0_*`: a large PCI/PCIe configuration-space mapping for device 0 SW downstream port 0, including vendor/device IDs, command/status, bridge windows, PM capability, PCIe capability, link/slot/device control and status, MSI, SSID, VSEC, VC, serial number, AER, ACS, DLF, 16GT, equalization, and lane margining fields.
- `RCC_STRAP*`: strap fields for device ID, revision IDs, function enable, legacy device type, and D1/D2 power-state support.
- `RCC_EP_DEV0_*`, `RCC_DWN_DEV0_*`, `RCC_DWNP_DEV0_*`: endpoint/downstream PCIe control, interrupt, RX/TX, error-reporting, hidden-register decode, LTR, DPA, requester ID, and link-speed strap fields. The same structures appear for both BIFDEC1 and RCCPORTDEC address blocks with `_0_` and `_1_` variants.
- `SHADOW_*`: shadow copies of bridge command, BAR, bus numbering, I/O and memory windows, prefetchable windows, and bridge-control fields.
- `BIFC_MISC_*`, `BIFC_BME_ERR_LOG`, `BIFC_RCCBIH_BME_ERR_LOG0`, `BIFC_DMA_ATTR_OVERRIDE_DEV0_F0_F1`: miscellaneous BIF controls, outstanding VC allocation, error logging for DMA/RCCBIH activity while bus mastering is low, and DMA attribute override fields.

Dependencies are implicit: consumers must combine these masks/shifts with register addresses defined elsewhere and with AMDGPU register read/write helpers. This file supplies bit layout only; it does not define access ordering, locking, reset behavior, or semantic policy.

Integration role is ABI/binary-tooling-relevant because these constants encode the hardware register contract. Driver code can use them to decode PCIe capability state, configure link behavior, mask/report AER errors, manage power-state and latency controls, and inspect RAS/BME fault conditions. Any mismatch between these macros and hardware documentation would cause incorrect MMIO/config-space manipulation.

Risks and sharp edges:

- The chunk begins and ends mid-file; the first visible line is a trailing mask from a previous register, and the final macro is truncated after `BIFC_DMA_ATTR_OVERRIDE_DEV0_F0_F1__TX_SNR_OVERIDE_P_DEV0_F0_MASK`.
- Some names include apparent generated spelling quirks such as `GENN`, `PRECEEDINGWR`, `OVERIDE`, and `STSTUS`; consumers must use exact names.
- Several fields are named `RESERVED` but still expose masks; writing reserved bits is generally risky unless hardware documentation says otherwise.
- Many duplicated per-lane and per-port macros differ only by lane/port index, so copy-paste mistakes are easy.
- Mask widths vary from 8/16-bit PCI config fields to full 32-bit fields; users must preserve unrelated bits during read-modify-write.

Study notes: treat this header as generated hardware metadata. Read symbols by address block first, then by register, then by field. For any write path, pair the `_MASK` with `_SHIFT`, preserve unmodified bits, and verify whether the target register is status, control, strap, shadow, or error-clear style before assuming write semantics.

### Chunk 11: `chunk-d830da72fb38-00011-of-00020`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`

This chunk is a generated-style C preprocessor header defining bitfield `__SHIFT` and `_MASK` macros for AMD NBIO 7.4 registers. It contains no functions, types, includes, or runtime logic; its role is to provide symbolic constants for packing, masking, and extracting hardware register fields.

Important visible macro groups include NBIF/BIFC controls for DMA attribute overrides, PASID checks/status, SDP disconnect behavior, performance counters, GSI arbitration, SMN master behavior, virtual wire controls, clock gating/deep sleep, power-break request, and atomic/PASID error logs. The DMA override groups are highly repetitive across device functions, for example `BIFC_DMA_ATTR_OVERRIDE_DEV0_F2_F3__...`, `DEV0_F4_F5`, and `DEV0_F6_F7`, each assigning two-bit fields across packed 32-bit registers.

The chunk also covers PCIe-facing reset and power-management state: `HARD_RST_CTRL`, `RSMU_SOFT_RST_CTRL`, `SELF_SOFT_RST`, `BIF_RST_MISC_CTRL*`, PF/VF FLR reset/status/mask registers, D3hot-to-D0 reset controls, D-state value registers, and reset interrupt status/mask fields. `DEV0_PF0_FLR_RST_CTRL` is more feature-rich than PF1-PF7, including VF and soft-PF controls, while later PF controls expose a smaller repeated subset.

RAS definitions appear under `nbio_nbif0_bif_ras_bif_ras_regblk`, with central control/status and leaf control/status registers. These macros distinguish error event detection, poison/parity detection, egress stall generation/propagation, and interrupt enable/status paths.

The visible PCI configuration block, `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`, maps standard PCI/PCIe config-space fields for endpoint function 0: vendor/device ID, command/status, BARs, subsystem IDs, PM capability, PCIe device/link capability/control/status, MSI/MSI-X, vendor-specific extended capabilities, VC resources, and serial-number capability list. The chunk ends mid-definition at `BIF_CFG_DEV0_EPF0_0_PCIE_DEV_SERIAL_NUM_ENH_CAP_LIST__NEXT_PTR_MASK`, so this is only a partial view.

Dependencies are purely compile-time: users need matching register address definitions elsewhere to know which register these masks apply to. The suffix convention is consistent: `REGISTER__FIELD__SHIFT` gives the low bit position, and `REGISTER__FIELD_MASK` gives the pre-shifted bit mask.

Main risks are hardware-description correctness and copy/paste generation drift. Many fields are repeated across PFs/VFs and address blocks; a single wrong mask or shift would silently target the wrong bit. Several masks use full-width or high-bit values such as `0xFFFFFFFFL`, `0x80000000L`, and 16-bit-looking masks without a full 32-bit width, so call sites must use integer types carefully enough to avoid signedness or truncation surprises.

Study notes: read this as an ABI contract with the ASIC register map, not as hand-written driver logic. The comments naming `addressBlock` boundaries are the best landmarks for navigation. When tracing behavior, search for these exact macro names or their register group prefixes in driver code that performs read-modify-write operations.

### Chunk 12: `chunk-d830da72fb38-00012-of-00020`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`

This chunk is a generated-style ASIC register bitfield header for AMD NBIO 7.4 PCIe/BIF configuration space. It defines only C preprocessor constants: `__SHIFT` and `_MASK` macros for extracting or composing fields in hardware registers. No functions, structs, includes, or executable logic are visible.

Important visible groups:

- `BIF_CFG_DEV0_EPF0_0_*`: extended PCIe capability fields for endpoint/function 0, including AER error status/masks/severity, BAR resize controls, power budget, DPA, secondary PCIe link controls, ACS/ATS/PRI/PASID, multicast, LTR, ARI, SR-IOV, TPH, data link feature, 16GT PHY/equalization, lane margining, VF resize BARs, and AMD GPU IOV vendor-specific registers.
- `BIF_CFG_DEV0_EPF1_0_*`: beginning of endpoint/function 1 PCI config fields, including vendor/device IDs, PCI command/status, class/revision/header/BIST, BARs, adapter IDs, capability pointers, power management, PCIe capability, MSI/MSI-X, vendor-specific capability, and VC resource registers.
- Repeated capability-list pattern: `CAP_ID`, `CAP_VER`, `NEXT_PTR` with masks like `0x0000FFFFL`, `0x000F0000L`, `0xFFF00000L`.
- Repeated lane patterns for lanes 0-15: equalization, 16GT presets, and margining control/status fields.
- GPU IOV vendor-specific fields expose VF/PF state: interrupt enables/status, soft PF FLR, HVVM mailbox bits, VF framebuffer size/offset slots `VF0_FB` through visible `VF30_FB`, scheduler DWORD arrays for UVD/VCE/GFX/UVD1, and P2P-over-XGMI enable masks.

Dependencies are implicit: this header is meant to be included by AMDGPU/NBIO register access code that already knows register addresses and performs MMIO or PCI config reads/writes. The macros provide ABI-relevant bit layout constants, not accessors. The visible file depends on consumers using matching address headers or register names elsewhere; those are not shown in the chunk.

Integration role: it is a low-level hardware contract layer. Driver code can combine a register value with `*_MASK` and `*_SHIFT` to decode fields, or construct writes by shifting values into masked positions. The EPF0 portion covers advanced PCIe and virtualization features; the EPF1 portion begins a second function’s PCI configuration map.

Risks and gotchas:

- The chunk starts mid-definition and ends truncated at `#define BIF_CFG_DEV0`, so this is not a complete file view.
- These constants must match silicon documentation exactly; a wrong mask or shift can silently program hardware incorrectly.
- Many fields are reserved or capability/status bits. Writing reserved masks such as `RESERVED_MASK` would be risky unless the consuming code preserves existing values.
- Several macros have doubled names like `*_MASK_MASK`, which is intentional from the register/field naming convention but easy to misread.
- Full-width masks use `0xFFFFFFFFL`; consumers should use compatible unsigned-width types to avoid sign-extension or narrowing surprises.

Study notes: read macro names as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. For a value `reg`, decode with `(reg & FIELD_MASK) >> FIELD_SHIFT`. For writes, preserve unrelated bits unless the register semantics say otherwise. The dense repetition suggests this file is generated from an ASIC register database, so edits should normally happen at the source generator/spec level rather than by hand.

### Chunk 13: `chunk-d830da72fb38-00013-of-00020`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`

This chunk is a generated-style AMD GPU NBIO register bitfield header. It defines `_SHIFT` and `_MASK` macros for PCIe/NBIO configuration-space registers, primarily for `BIF_CFG_DEV0_EPF1_0_*` and then transitions into the `nbio_nbif0_bif_cfg_dev0_epf0_vf0_bifcfgdecp` address block for `BIF_CFG_DEV0_EPF0_VF0_0_*`.

Purpose: provide compile-time constants for extracting or composing hardware register fields. There are no functions, types, or executable logic in this chunk.

Important symbol groups:
- PCIe capability and extended capability headers: `*_ENH_CAP_LIST`, `*_CAP_LIST`, `*_CAP_ID`, `*_CAP_VER`, `*_NEXT_PTR`.
- Advanced Error Reporting fields: `PCIE_UNCORR_ERR_STATUS`, `PCIE_UNCORR_ERR_MASK`, `PCIE_UNCORR_ERR_SEVERITY`, `PCIE_CORR_ERR_STATUS`, `PCIE_CORR_ERR_MASK`, `PCIE_ADV_ERR_CAP_CNTL`, and TLP header/prefix logs.
- Resizable BAR and VF resizable BAR fields: `PCIE_BAR{1..6}_CAP/CNTL`, `PCIE_VF_RESIZE_BAR{1..6}_CAP/CNTL`.
- Virtualization/IOMMU-related capability fields: `ACS`, `ATS`, `PAGE_REQ`, `PASID`, `ARI`, `SRIOV`, and `MC`.
- PCIe link training/equalization fields: `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`, lane equalization fields for lanes 0-15, and 16GT-specific equivalents.
- PCIe margining fields: `MARGINING_*` plus per-lane margining control/status fields for lanes 0-15.
- AMD GPU IOV vendor-specific fields: `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*`, including SR-IOV shadow state, interrupt enable/status, reset control, HVVM mailbox registers, framebuffer allocation per VF, scheduler offsets, and scheduler DW payload registers.

Dependencies are implicit: consumers must combine these macros with register addresses from related AMD ASIC register headers and with driver helpers that read/write hardware registers. The visible chunk itself has no includes or guards, so those are outside this partial view.

Integration role: this file is ABI-adjacent hardware interface data for the AMD DRM driver. Correct masks and shifts are critical for PCI config emulation, SR-IOV/VF handling, PCIe error reporting, link management, BAR sizing, mailbox communication, and vendor-specific GPU virtualization control.

Risks:
- The file is highly repetitive and likely generated; manual edits are error-prone.
- Many fields are security- and isolation-relevant, especially `ACS`, `ATS`, `PASID`, `PRI`, `SRIOV`, mailbox, and per-VF framebuffer allocation fields.
- Mask width mismatches can silently corrupt neighboring hardware fields.
- The chunk starts and ends mid-file. The first visible token is incomplete, and the final visible definition ends with `...ATOMICOP_EGRESS_BLOCKED_SEVERITY_MASK 0x0`, which may be truncated by the chunk boundary rather than the actual file value.

Study notes:
- Naming pattern is consistent: `REGISTER__FIELD__SHIFT` gives bit offset; `REGISTER__FIELD_MASK` gives the bit mask.
- Many registers mirror PCIe spec concepts, so comparing field names against PCIe AER, SR-IOV, ATS, PASID, ACS, and link capability layouts helps interpret usage.
- For compiler or tooling research, this is a stress case for preprocessing-scale symbol tables: huge macro volume, long identifiers, repeated schema-like structure, and no semantic C constructs beyond `#define`.

### Chunk 14: `chunk-d830da72fb38-00014-of-00020`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`

This chunk is a partial view of a large AMD DRM ASIC register bitfield header for NBIO 7.4. It defines C preprocessor constants for register field shifts and masks, using the pattern:

`REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`

The visible content covers PCIe configuration-space style fields for `BIF_CFG_DEV0_EPF0` virtual functions, mainly `VF1`, `VF2`, `VF3`, and the beginning of `VF4`; it also includes the tail of `VF0`. Each VF block repeats the same register layout with only the VF index changed.

Important symbols include masks/shifts for:

- PCI identity/config fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, `REVISION_ID`, class/subclass/interface fields, BARs `BASE_ADDR_1` through `BASE_ADDR_6`, `ROM_BASE_ADDR`, `CAP_PTR`, interrupt line/pin.
- PCIe capability fields: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`.
- MSI/MSI-X fields: `MSI_CAP_LIST`, `MSI_MSG_CNTL`, MSI address/data/mask/pending registers, `MSIX_CAP_LIST`, `MSIX_MSG_CNTL`, `MSIX_TABLE`, `MSIX_PBA`.
- PCIe vendor-specific and advanced error reporting capability fields: `PCIE_VENDOR_SPECIFIC_*`, `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, `PCIE_UNCORR_ERR_STATUS`, `PCIE_UNCORR_ERR_MASK`, `PCIE_UNCORR_ERR_SEVERITY`, `PCIE_CORR_ERR_STATUS`, `PCIE_CORR_ERR_MASK`, `PCIE_ADV_ERR_CAP_CNTL`, header/TLP prefix logs.
- ATS/ARI enhanced capability fields: `PCIE_ATS_*` and `PCIE_ARI_*`.

Dependencies are purely preprocessor-level: this chunk declares constants only and contains no includes, functions, types, or executable logic. Consumers are expected to combine these masks/shifts with register reads/writes elsewhere in the AMDGPU driver. The `L` suffix marks constants as long integer literals, which matters for C expression typing when used in bit operations.

Integration role: this header acts as the hardware register contract for NBIO PCIe configuration decode fields. Driver code can use these definitions to extract, set, clear, or compare specific bits without hard-coding numeric bit positions. The repeated VF blocks suggest support for SR-IOV-style virtual-function register access or decoding, but only the visible names establish the VF-specific mapping.

Risks and caveats:

- The chunk begins mid-token/definition (`1000000L`) and ends mid-block, so it is not independently parseable as shown.
- The file is likely generated or hardware-spec-derived; manual edits risk desynchronizing masks from silicon documentation.
- Repeated VF blocks create high copy/paste surface area. A wrong VF index or stale duplicate value would be hard to detect by inspection.
- Several fields are named `RESERVED`; using those masks for writes could unintentionally touch reserved hardware bits if consumers are careless.
- Mask names such as `..._MASK__FIELD_MASK_MASK` are awkward but systematic; tooling must preserve exact macro names.

Study notes: read this as a register map, not as normal program logic. For any field, the `__SHIFT` gives the starting bit and the `_MASK` gives the occupied bits. Multi-bit fields such as `LINK_WIDTH_MASK 0x000003F0L` or `MAX_READ_REQUEST_SIZE_MASK 0x7000L` require masking then shifting. Single-bit controls such as `INITIATE_FLR_MASK 0x8000L`, `MSIX_EN_MASK 0x8000L`, or `ATC_ENABLE_MASK 0x8000L` can be tested directly after masking.

### Chunk 15: `chunk-d830da72fb38-00015-of-00020`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for NBIO 7.4 BIF/PCIe configuration space. It defines `#define` constants for bit shifts and masks, not executable logic. The visible range starts mid-register for `VF4`, then contains repeated address blocks for virtual functions `VF5`, `VF6`, and most of `VF7`.

Important symbols are macro families named like `BIF_CFG_DEV0_EPF0_VF5_0_DEVICE_CAP2__LTR_SUPPORTED_MASK` and matching `__SHIFT` definitions. Covered register groups include standard PCI config/header fields (`VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision/header/BIST, BARs, subsystem IDs, interrupt line/pin), PCIe capability fields (`PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`, `DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`), MSI/MSI-X fields, vendor-specific extended capability headers/scratch registers, AER status/mask/severity/capability/header-log fields, ATS capability/control, and ARI capability/control.

Dependencies are implicit: consumers need these macros alongside register address definitions from companion ASIC register headers. The `L` suffix on mask constants makes them C integer constants suitable for bit operations in kernel/driver code. There are no includes, types, functions, or validation logic visible in this chunk.

Its integration role is ABI/binary-tooling relevant because these constants encode hardware register layout. Driver code can read/write PCIe/NBIO register values by applying the mask and shift pairs. The repeated `VF5`, `VF6`, and `VF7` blocks suggest per-virtual-function SR-IOV configuration register maps, with nearly identical layouts per VF.

Risks are mostly maintenance and correctness risks: any wrong mask or shift silently targets the wrong hardware bit. The repetition across VF blocks invites generated-file drift or copy/paste inconsistencies, although the visible `VF5`, `VF6`, and `VF7` patterns appear structurally identical where shown. The chunk is truncated at both ends, so the full file guard, includes, address macros, and final `VF7` definitions are not visible.

Study notes: treat this as hardware schema, not hand-written business logic. When using a field, pair its `__MASK` and `__SHIFT`; do not assume field width from the name alone. Reserved fields are explicitly represented for some registers, but should not be written unless the surrounding driver code documents that behavior.

### Chunk 16: `chunk-d830da72fb38-00016-of-00020`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO 7.4 register bitfield mask/shift header. The visible content defines C preprocessor constants for PCIe configuration-space fields of SR-IOV virtual functions under `BIF_CFG_DEV0_EPF0_VF*_0_*`, mostly for `VF8`, `VF9`, `VF10`, and the start of `VF11`; it begins with the tail of `VF7` and ends mid-definition in `VF11`.

Important symbols are all `#define` pairs of the form `...__FIELD__SHIFT` and `...__FIELD_MASK`. They describe bit positions and masks for standard PCI/PCIe config registers: vendor/device IDs, command/status, class/revision/header/BIST, BARs, subsystem adapter ID, ROM base, capability pointer, interrupt line/pin, PCIe capability structures, device/link capability/control/status, MSI/MSI-X, vendor-specific extended capability, AER status/mask/severity/control, header/TLP prefix logs, ATS, and ARI. Example high-impact controls include `BUS_MASTER_EN`, `MEM_ACCESS_EN`, `INT_DIS`, `INITIATE_FLR`, `MAX_PAYLOAD_SIZE`, `MAX_READ_REQUEST_SIZE`, `LINK_DIS`, `RETRAIN_LINK`, `MSI_EN`, `MSIX_EN`, `ATC_ENABLE`, and ARI function group fields.

There are no functions, types, includes, or executable logic in this chunk. Its dependency model is compile-time textual inclusion: other AMDGPU/NBIO code can include this header and use the constants to extract or compose register fields when reading or writing hardware config registers. The repeated `VF8`/`VF9`/`VF10`/`VF11` blocks are structurally identical in the visible portion except for the VF index in the macro names, suggesting per-virtual-function register layouts share the same bit definitions.

Integration role is ABI/hardware-facing rather than application-facing. These macros form the contract between driver code and the NBIO PCIe register layout; wrong masks or shifts would cause incorrect MMIO/config-space programming, broken PCIe capability reporting, interrupt setup failures, bad AER handling, or SR-IOV VF misconfiguration.

Risks and study notes: treat this file as generated register metadata and avoid hand editing unless regenerating from the authoritative hardware register source. Mask constants use `L` suffixes and include full-width values like `0xFFFFFFFFL`; consumers should use appropriate unsigned-width types to avoid sign/width surprises. The chunk boundaries are partial: the first visible line appears clipped before a `#define`, and the final line ends at `BIF_CFG_DEV0_EPF0_VF11_0_LINK_CNTL2__H`, so conclusions should be limited to the visible definitions.

### Chunk 17: `chunk-d830da72fb38-00017-of-00020`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`

This chunk is a generated-style AMDGPU NBIO 7.4 register bitfield header. It defines `#define` constants for register field shifts and masks, not executable logic. The visible section covers PCI/PCIe configuration-space fields for `BIF_CFG_DEV0_EPF0` virtual functions, mainly the end of `VF11`, full repeated blocks for `VF12`, `VF13`, `VF14`, and the start of `VF15`.

Important symbol pattern:

- `BIF_CFG_DEV0_EPF0_VF*_0_<REGISTER>__<FIELD>__SHIFT`
- `BIF_CFG_DEV0_EPF0_VF*_0_<REGISTER>__<FIELD>_MASK`

The repeated registers model standard PCI/PCIe config capabilities: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision fields, BARs, MSI/MSI-X capability fields, PCIe device/link capability/control/status registers, AER registers, ATS, ARI, and vendor-specific enhanced capabilities. Examples include `DEVICE_CNTL__INITIATE_FLR_MASK`, `LINK_STATUS__NEGOTIATED_LINK_WIDTH_MASK`, `MSIX_MSG_CNTL__MSIX_EN_MASK`, `PCIE_UNCORR_ERR_STATUS__ECRC_ERR_STATUS_MASK`, and `PCIE_ATS_CNTL__ATC_ENABLE_MASK`.

Dependencies are purely preprocessor-level: downstream C code can include this header and combine these constants with register read/write helpers from elsewhere. This file depends on consistent naming with companion AMD ASIC register address headers, but this chunk contains only field encodings, not register offsets or helper macros.

Integration role is hardware ABI-adjacent: these constants encode the NBIO register layout expected by the AMD GPU driver. Consumers use the masks and shifts to extract or update fields in MMIO/config-space values for SR-IOV virtual functions and PCIe capability management.

Risks:

- The file is highly repetitive, so copy-generation errors can silently affect only one VF/register field.
- Mask/shift mismatches would produce incorrect hardware programming or diagnostics.
- Many fields are PCIe control/error-reporting bits; wrong use can affect FLR, MSI/MSI-X, ATS/ARI, AER logging, or link behavior.
- This is a partial chunk ending mid-`VF15_0_COMMAND`, so the complete VF15 block cannot be assessed here.

Study notes: treat this as declarative hardware metadata. The useful way to read it is by grouping by VF block, then by PCI capability group. `*_MASK` gives the bit range, and `*_SHIFT` gives the right-shift amount needed after masking. Repetition across `VF12`, `VF13`, and `VF14` suggests these virtual functions expose the same PCIe config layout.

### Chunk 18: `chunk-d830da72fb38-00018-of-00020`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`

This chunk is a C preprocessor register-field mask/shift header for AMD NBIO 7.4 PCIe/BIF hardware blocks. It contains no functions or types, only `#define` constants mapping register field names to bit shifts and masks.

Purpose: provide symbolic bitfield definitions for driver code that reads, writes, or modifies AMD GPU NBIO PCIe configuration and link-control registers. The visible portion covers SR-IOV virtual function PCI config fields, PCIe capability structures, AER/error reporting, MSI/MSI-X, ATS/ARI, PCIe TX/RX datapath controls, link training, speed/width negotiation, power management, equalization, and debug/status registers.

Important symbols/configuration:
- `BIF_CFG_DEV0_EPF0_VF15_0_*`: PCI config-space-style fields for virtual function 15, including `COMMAND`, `STATUS`, class/revision IDs, BARs, MSI/MSI-X, PCIe capabilities, AER, ATS, and ARI.
- `PCIEP_*` / `PSWUSP0_PCIE_*`: per-port PCIe pipeline and upstream-port controls, including error injection, RX/TX behavior, SR-IOV mapping, NAK counters, link control, speed control, and lane/link state history.
- `PCIE_LC_*`: link controller masks for training, width/speed changes, ASPM/L1 substates, equalization at 8GT/16GT, retimer detection, SRIS, and state tracing.
- `PCIE_*`: broader PCIe directory registers for control, config overrides, tracking, bandwidth/performance counters, CI/SDP controls, physical layer status, last TLP capture, and I2C register access.
- Naming convention is consistent: `REGISTER__FIELD__SHIFT` gives the right-shift amount; `REGISTER__FIELD_MASK` gives the already-positioned bit mask.

Dependencies: this chunk has no direct includes or code dependencies visible. It is intended to be consumed by C driver code alongside matching address/register-offset headers. The constants depend on AMD hardware register layout correctness.

Integration role: driver code can use these masks with register access helpers to extract or update specific hardware fields without hard-coded bit positions. This header is ABI/binary-tooling relevant because wrong masks or shifts would program hardware registers incorrectly.

Risks:
- The file is generated-style and very large; manual edits are high risk.
- Mask/shift mismatches would silently corrupt PCIe configuration, link training, interrupt, power-management, or error-reporting behavior.
- Some names are easy to misuse because status, mask, and severity registers share nearly identical field names, e.g. `PCIE_UNCORR_ERR_STATUS`, `PCIE_UNCORR_ERR_MASK`, and `PCIE_UNCORR_ERR_SEVERITY`.
- Several registers expose error-injection and override controls; using these in production paths without strict gating could destabilize PCIe links.
- The chunk begins mid-token (`TEPPING_MASK`), so this is not a complete-file view.

Study notes:
- Treat this as hardware schema, not executable logic.
- Pair each mask with its matching shift from the same register/field prefix.
- Group symbols by address block comments: `nbio_pcie0_pswusp0_pciedir_p` and `nbio_pcie0_pciedir` are visible in this chunk.
- For debugging PCIe issues, the most relevant visible areas are AER fields, `PCIE_LC_STATE*`, `PCIE_LINK_MANAGEMENT_*`, NAK counters, last-TLP logs, and link speed/width controls.

### Chunk 19: `chunk-d830da72fb38-00019-of-00020`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`

This chunk is a generated-style AMD GPU NBIO 7.4 register bitfield header. It contains only preprocessor constants: `__SHIFT` values and corresponding bit `MASK` values for PCIe/NBIO registers. The file’s role is to let driver code compose, extract, and test hardware register fields without hard-coded bit math.

Important visible register groups:

- PCIe performance counters: `PCIE_PERF_CNTL_*`, `PCIE_PERF_COUNT0_*`, `PCIE_PERF_COUNT1_*`, and `PCIE_PERF_CNTL_EVENT{0,1}_PORT_SEL`.
  These define event selectors, upper counter bits, full 32-bit counter masks, and per-clock-domain port selectors for `TXCLK`, `MST_R_CLK`, `MST_C_CLK`, `SLV_R_CLK`, `SLV_S_C_CLK`, `SLV_NS_C_CLK`, and `TXCLK2`.
- PCIe HIP aperture registers: `PCIE_HIP_REG0` through `PCIE_HIP_REG8`.
  These expose APT base/limit high/low fields, enable bits, PASID mode, request AT/IO modes, and HIP mask fields.
- PRBS diagnostics: `PCIE_PRBS_*`.
  Includes PRBS clear/status/free-run/misc/user-pattern/bit-count/error-count registers. Error counters are repeated for lanes or channels `0` through `15`.
- Software reset control: `SWRST_COMMAND_STATUS`, `SWRST_GENERAL_CONTROL`, `SWRST_COMMAND_*`, `SWRST_CONTROL_*`, and endpoint reset controls.
  These define reset trigger/status bits, reset-enable controls, write-enable/atomic/reconfigure controls, BIF reset domains, AXI/PCFG/LNCT/MNTR/HLTR/CPM/PHY reset bits, and training hold bits.
- Clock/power management: `CPM_CONTROL`, `PCIE_PGMST_CNTL`, `PCIE_PGSLV_CNTL`, and `RSMU_POWER_GATING_CONTROL`.
  These cover dynamic clock gating, L1/L1.1/L1.2 power gating, idle indicators, power-gate hysteresis, and MAC/PHY power-gate controls.
- SMN/RSMU/LNC/int routing: `SMN_APERTURE_ID_*`, `RSMU_*`, `LNCNT_*`, `LNC_*_WACC_REGISTER`, `SMU_INT_PIN_SHARING_PORT_INDICATOR`, and `SMU_PCIE_DF_Address`.
  These define aperture IDs, RSMU message/invalid-access behavior, BIOS timer fields, lane count/window/weight counters, interrupt sharing status, and a DF-address field.
- SR-IOV virtual-function address blocks for `VF0` through part of `VF7`.
  Repeated blocks include `MM_INDEX`, `MM_DATA`, `MM_INDEX_HI`, RCC error logs, doorbell aperture enable, config memory size/reserved, IOV function identifier, BME status, atomic error logs, doorbell self-ring GPA aperture base/control, HDP coherency flush controls, GPU HDP flush request/done bits for `CP0`-`CP9` and `SDMA0`-`SDMA1`, transaction-pending bits, GFX address LUT bypass, mailbox data/control/interrupt registers, VM/HV mailbox fields, and MSI-X vector table/PBA fields.

Dependencies are entirely preprocessor-level. This header depends on consumers knowing the register addresses from companion AMD ASIC register headers; this file only provides field positions and masks. Typical integration is through AMDGPU register access helpers that read a 32-bit register, mask/shift fields, and write modified values back.

Risks and sharp edges:

- The constants encode hardware ABI. Any wrong shift or mask can cause incorrect MMIO programming, missed interrupts, bad reset sequencing, broken SR-IOV behavior, or PCIe/link instability.
- Many fields are repeated across VFs with identical layouts but distinct macro prefixes. Copy/paste mistakes are hard to spot visually.
- Several registers include status/clear bit pairs, such as atomic error and BME status fields. Driver code must distinguish read-status bits from write-clear bits.
- `0xFFFFFFFFL` and high-bit masks such as `0x80000000L` rely on expected integer width/sign behavior in C macro use; consumers should keep operations in unsigned 32-bit contexts.
- The chunk starts mid-file and ends mid-definition at `#define RCC_DE`, so surrounding include guards, address definitions, and the rest of the `VF7` MSI-X block are not visible here.

Study notes: this is not algorithmic code; the useful mental model is a register schema. Group macros by hardware function first, then by repeated VF instance. For compiler or tooling work, this file is a stress case for large macro tables, long identifiers, duplicated generated patterns, and ABI-sensitive constants that should be parsed exactly rather than reformatted or inferred.

### Chunk 20: `chunk-d830da72fb38-00020-of-00020`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`

This chunk is the tail of an AMDGPU NBIO 7.4 register shift/mask header. It contains C preprocessor definitions for bitfield positions and masks used when packing, unpacking, or testing NBIO/BIF/RCC register values. The visible content is data-only: no functions, structs, includes, or executable logic.

Important symbol families:

- `BIF_BX_DEV0_EPF0_VF{8..15}_*`: per-virtual-function BIF/NBIO register fields.
- `RCC_DEV0_EPF0_VF{7..15}_GFXMSIX_*`: MSI-X table/PBA field masks for vectors 0-2.
- `*_MM_INDEX`, `*_MM_DATA`, `*_MM_INDEX_HI`: indirect MMIO index/data fields.
- `*_RCC_ERR_LOG`, `*_BIF_BME_STATUS`, `*_BIF_ATOMIC_ERR_LOG`: SR-IOV/access/DMA/atomic error status and clear bits.
- `*_DOORBELL_SELFRING_GPA_APER_*`: doorbell aperture base/control fields.
- `*_GPU_HDP_FLUSH_REQ` and `*_GPU_HDP_FLUSH_DONE`: flush request/done bits for `CP0`-`CP9`, `SDMA0`, and `SDMA1`.
- `*_MAILBOX_*` and `*_BIF_VMHV_MAILBOX`: transmit/receive message buffer, valid, ack, and interrupt-enable fields.
- `IOHC_INTERRUPT_EOI`: end-of-interrupt bits for `SMI`, `SCI`, and `NMI`.
- `RAS_GLOBAL_STATUS_LO/HI`: RAS parity, hotplug, software, APML, sync-field, PCIe, and NBIF error status bits.

Dependencies are implicit: users must combine these macros with matching register address definitions from other AMD ASIC register headers. The naming convention encodes block, device/function, VF index, register, field, and whether the macro is a `__SHIFT` or `_MASK`.

Integration role: this header supports low-level AMDGPU driver code that needs stable symbolic access to hardware register bitfields, especially SR-IOV virtual functions, MSI-X interrupt programming, mailbox communication, doorbell aperture configuration, HDP coherency flushes, and RAS/interrupt status handling.

Risks:

- These macros are hardware ABI-like constants; incorrect masks or shifts can silently corrupt register programming.
- The VF blocks are highly repetitive, so copy/generated errors are hard to detect by review.
- Many status registers pair low status bits with higher clear bits, for example `BIF_ATOMIC_ERR_LOG`; callers must know write-clear semantics from the register spec or nearby driver usage.
- `MSG_ADDR_LO` masks start at bit 2 (`0xFFFFFFFC`), implying alignment-sensitive MSI-X address handling.
- This chunk starts mid-file, so file guards, generated-source comments, includes, and earlier VF definitions are not visible here.

Study notes: treat this as generated register metadata rather than hand-authored logic. When reading driver code that uses these symbols, look for helper macros that apply `MASK` and `SHIFT` together. For SR-IOV behavior, compare patterns across `VF8`-`VF15`; the fields appear structurally identical, which suggests indexed hardware instances represented as flattened macros.
