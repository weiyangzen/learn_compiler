# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`
Chunk count: 14

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h/chunk-2538d7a2cb6d-00001-of-00014_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h/chunk-2538d7a2cb6d-00002-of-00014_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h/chunk-2538d7a2cb6d-00003-of-00014_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h/chunk-2538d7a2cb6d-00004-of-00014_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h/chunk-2538d7a2cb6d-00005-of-00014_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h/chunk-2538d7a2cb6d-00006-of-00014_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h/chunk-2538d7a2cb6d-00007-of-00014_research.md` |
| 8 | 1835008-2097152 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h/chunk-2538d7a2cb6d-00008-of-00014_research.md` |
| 9 | 2097152-2359296 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h/chunk-2538d7a2cb6d-00009-of-00014_research.md` |
| 10 | 2359296-2621440 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h/chunk-2538d7a2cb6d-00010-of-00014_research.md` |
| 11 | 2621440-2883584 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h/chunk-2538d7a2cb6d-00011-of-00014_research.md` |
| 12 | 2883584-3145728 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h/chunk-2538d7a2cb6d-00012-of-00014_research.md` |
| 13 | 3145728-3407872 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h/chunk-2538d7a2cb6d-00013-of-00014_research.md` |
| 14 | 3407872-3429260 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h/chunk-2538d7a2cb6d-00014-of-00014_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-2538d7a2cb6d-00001-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`

**Purpose:** Generated AMDGPU register bitfield header for NBIF 6.3.1. This chunk defines C preprocessor `*_SHIFT` and `*_MASK` constants for NBIF/PCIe configuration-space registers, not register addresses or access logic.

**Important symbols/configuration:** The file starts with an include guard `_nbif_6_3_1_SH_MASK_HEADER`. Visible address blocks include `nbif_bif_cfg_dev0_rc_bifcfgdecp`, `nbif_bif_cfg_dev0_epf0_bifcfgdecp`, and the beginning of `nbif_bif_cfg_dev0_epf0_vf0_bifcfgdecp`. Major register families covered include `IRQ_BRIDGE_CNTL`, PF0 PCI config fields such as vendor/device IDs, command/status, class/header/BAR/ROM registers, PCIe capability/link/device control/status registers, MSI/MSI-X, vendor-specific extended capabilities, VC, AER, resizable BAR, power budget, DPA, secondary PCIe, lane equalization, ACS, PASID, LTR, ARI, SR-IOV, DLF, 16GT/32GT link fields, and margining lane controls. The VF0 section mirrors a subset of PF0 PCI/PCIe/MSI/MSI-X/AER-related definitions.

**Dependencies:** This header has no visible includes and exposes only macros. Consumers must provide register read/write helpers and likely pair these masks with address/offset definitions from other generated ASIC headers, which are not present in this chunk.

**Integration role:** It is low-level hardware ABI metadata for AMD DRM code. Driver code can use these constants to extract or program NBIF PCIe configuration fields with expressions like `(value & FIELD_MASK) >> FIELD_SHIFT` or by composing masked values for writes.

**Risks:** These constants encode hardware layout directly, so off-by-one shifts or stale generated data would cause incorrect PCIe/NBIF programming. Several fields are control/status/error related, so callers must know access semantics such as reserved bits, write-one-to-clear status, and capability-dependent writes; this header does not enforce any of that. Macros use `L`-suffixed constants, so type width expectations should be handled carefully in mixed 32/64-bit expressions. The chunk ends mid-definition at `BIF_CFG_DEV0_EPF0_VF0_PCIE_UNCORR_ERR_STATUS__UNEXP_CPL_STATUS_MASK`, so the visible source is incomplete.

**Study notes:** Treat this as declarative register-schema data, not logic. The naming pattern is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`; fields named `*_MASK` produce doubled names such as `...__DLP_ERR_MASK_MASK`. The PF0 and VF0 sections are useful for comparing physical-function versus virtual-function PCIe capability exposure, especially around SR-IOV, MSI/MSI-X, AER, BAR sizing, ACS/PASID/ARI, and high-speed link training fields.

### Chunk 2: `chunk-2538d7a2cb6d-00002-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`

Partial header chunk containing C preprocessor bitfield definitions for AMD NBIF 6.3.1 PCIe/BIF configuration registers. This slice starts mid-`VF0` PCIe uncorrectable-error status definitions, then covers repeated register field shift/mask macros for `BIF_CFG_DEV0_EPF0_VF1`, `VF2`, `VF3`, and begins `VF4`.

Important symbols are macro pairs following the pattern:

- `...__FIELD__SHIFT`: bit offset, usually hex literals such as `0x4`, `0x10`, `0x1f`.
- `...__FIELD_MASK`: bit mask, usually `L`-suffixed integer constants such as `0x00000010L`, `0xFFFFFFFFL`.

Visible register groups include standard PCI/PCIe configuration fields: vendor/device IDs, command/status, revision/class codes, BARs, ROM base, capability pointers, PCIe capability/control/status, link capability/control/status, device cap/control/status v2, MSI/MSI-X capability state, vendor-specific enhanced capability headers, AER uncorrectable/correctable error status/mask/severity, AER header logs, TLP prefix logs, and ARI capability/control fields.

There are no functions, structs, includes, or runtime logic in this chunk. Its role is ABI/binary-tooling-relevant: it defines exact bit layouts used by driver code or register tooling to read, compose, mask, or decode MMIO/config-space register values for SR-IOV virtual functions. The `addressBlock` comments identify repeated hardware register blocks such as `nbif_bif_cfg_dev0_epf0_vf1_bifcfgdecp`.

Dependencies are implicit through inclusion by other C headers/source; this chunk itself has no visible compile-time dependencies beyond the C preprocessor. The constants mirror PCIe-defined fields, including AER, MSI/MSI-X, ARI, link training/equalization, FLR, atomic ops, ECRC, LTR, OBFF, DRS, and TLP prefix support.

Risks: the file is highly repetitive and likely generated, so manual edits are error-prone. Similar macro names differ only by `VF1`/`VF2`/`VF3`/`VF4`, making copy/paste mistakes hard to see. Some names naturally produce doubled suffixes like `...ERR_MASK__DLP_ERR_MASK_MASK`; consumers must distinguish register names from field names. The chunk boundary is partial: it begins after an omitted line and ends mid-`VF4_PCIE_CAP`, so conclusions about the full header layout or guards are unavailable here.

Study notes: treat this as a register schema, not algorithmic code. To understand usage, map one register group at a time: identify the register prefix, then use `MASK` to isolate bits and `SHIFT` to align values. The repeated VF blocks indicate consistent per-virtual-function PCIe config layouts, useful for comparing VF behavior or generating decoders.

### Chunk 3: `chunk-2538d7a2cb6d-00003-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`

This chunk is a generated AMDGPU NBIF register bitfield header. It defines C preprocessor `#define` constants for register field shifts and masks, mainly for PCI/PCIe configuration-space views of SR-IOV virtual functions under `BIF_CFG_DEV0_EPF0_VF*`.

Visible coverage includes the tail of `VF4`, full repeated blocks for `VF5` and `VF6`, and the beginning of `VF7`. Each register field has a `__SHIFT` and `__MASK` macro, for example `BIF_CFG_DEV0_EPF0_VF5_DEVICE_CNTL__MAX_PAYLOAD_SIZE__SHIFT` plus `..._MASK`.

Important groups:
- PCI config identity/control: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision/header/BIST fields.
- BAR and ROM config: `BASE_ADDR_1` through `BASE_ADDR_6`, `ROM_BASE_ADDR`, `CARDBUS_CIS_PTR`, `ADAPTER_ID`.
- PCIe capability registers: `PCIE_CAP_LIST`, `PCIE_CAP`, `DEVICE_CAP`, `DEVICE_CNTL`, `DEVICE_STATUS`, `LINK_CAP`, `LINK_CNTL`, `LINK_STATUS`.
- PCIe Gen/extended controls: `DEVICE_CAP2`, `DEVICE_CNTL2`, `LINK_CAP2`, `LINK_CNTL2`, `LINK_STATUS2`.
- Interrupt capabilities: MSI and MSI-X control/address/data/mask/pending/table/PBA fields.
- Advanced capabilities: vendor-specific enhanced capability headers, AER uncorrectable/correctable status/mask/severity, AER control, TLP header/prefix logs, and ARI capability/control fields.

Dependencies are purely preprocessor-level: this file supplies constants for other AMDGPU/NBIF code to compose, extract, or test bitfields in memory-mapped or PCI config registers. The actual register addresses, accessors, and call sites are not visible in this chunk.

Integration role: these macros form the ABI-facing hardware register contract for NBIF 6.3.1. Driver code can use the `*_MASK` values to isolate fields and the `*_SHIFT` values to normalize them. The repeated `VF4`/`VF5`/`VF6`/`VF7` prefixes indicate per-virtual-function register layouts with identical field structure.

Risks:
- The chunk starts and ends mid-file; the first visible token is incomplete, and `VF7_MSIX_MSG_CNTL__MSIX_EN__SHIFT` is cut off.
- Heavy repetition makes copy/paste or generator errors hard to spot; wrong `VF*` prefixes would target the wrong virtual function definition.
- Status, mask, severity, and control fields often share bit positions but have different hardware semantics; the header encodes positions only, not read/write behavior.
- Some fields are full-width `0xFFFFFFFFL`; consumers must use the correct register width and unsigned handling.

Study notes: read macro names as `REGISTER__FIELD__SHIFT/MASK`. For example, `BIF_CFG_DEV0_EPF0_VF6_LINK_STATUS__NEGOTIATED_LINK_WIDTH_MASK` identifies the negotiated PCIe link width bits for VF6 link status. This file is data-definition infrastructure, not executable logic.

### Chunk 4: `chunk-2538d7a2cb6d-00004-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`

Partial generated-style AMDGPU NBIF register field header. This chunk contains `#define` constants for bit shifts and masks, not executable logic. The visible scope covers PCI/PCIe configuration-space fields for `DEV0_EPF0_VF7`, a large `DEV0_EPF1` block, BIF indirect access blocks, system/BIOS/driver/FW scratch registers, RCC downstream/endpoint PCIe controls, and BIF core controls.

Important symbol patterns:
- Register field macros use `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- `BIF_CFG_DEV0_EPF1_*` describes PCI config capability fields: vendor/device IDs, command/status, BARs, ROM, MSI/MSI-X, PM, PCIe capabilities, AER, ARI, ACS, PASID, LTR, SR-IOV, DPA, resizable BAR, VF resizable BAR, lane equalization, and power budgeting.
- `BIF_CFG_DEV0_EPF0_VF7_*` continues from an earlier virtual-function block, especially MSI-X, vendor-specific caps, AER, ARI.
- `BIF_BX0_*` covers NBIF/BIF system-side controls: indirect MMIO/PCIe index/data registers, scratch registers, MMIO register CAM remaps, doorbell control/interrupts, FB enable, reset, BACO power state controls, ring buffer controls, mailbox index, pad controls.
- `RCC_DWN*` and `RCC_EP*` macros expose downstream/endpoint PCIe control bits for error reporting, link speed straps through Gen5, hidden config decode enables, LTR, FLR behavior, PASID/TPH receive handling, requester ID, and endpoint interrupts.

Dependencies and integration:
- This header is intended to be included by AMDGPU kernel driver code that reads or writes ASIC registers using companion address headers. The masks/shifts are the ABI-like contract between driver code and hardware register layouts.
- It depends on C preprocessor usage only; no types, functions, or includes are visible in this chunk.
- The macros likely pair with register offsets from related `*_d.h` files and helper macros for field extraction/update elsewhere in the driver.

Risks:
- Hand-editing is high risk: one incorrect mask or shift can silently corrupt PCIe capability programming, interrupt handling, SR-IOV layout, BAR sizing, power management, or reset behavior.
- Several fields are security/isolation relevant: ACS, PASID, SR-IOV VF BARs, VF enable/reset, requester ID, doorbell translation checks, and invalid SR-IOV register access interrupt enable.
- Many masks use `L` suffix and full-width constants such as `0xFFFFFFFFL`; consumers must avoid signed-width surprises on unusual compile contexts.
- This chunk begins mid-definition and ends with a lone `/`, so it is not independently parseable as a complete header excerpt.

Study notes:
- Treat this file as generated register metadata. Learn the naming convention first, then map each prefix to hardware scope: `BIF_CFG` for PCI config capabilities, `BIF_BX` for BIF block control, `RCC_*` for PCIe root/endpoint control.
- For field extraction, expected pattern is `(value & FIELD_MASK) >> FIELD_SHIFT`; for writes, clear the mask before shifting the new value into position.
- PCIe feature areas worth cross-referencing with driver use sites are AER error masks/status, MSI/MSI-X enable/data/address fields, SR-IOV VF layout, ACS/PASID isolation, and BACO/doorbell/ring-buffer controls.

### Chunk 5: `chunk-2538d7a2cb6d-00005-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`

This chunk is a generated bitfield-definition header for AMD NBIF 6.3.1 registers. It does not implement logic; it defines `__SHIFT` and `__MASK` macros that other DRM/AMDGPU code uses to pack/unpack MMIO register fields safely. The visible portion is heavily focused on PCIe/NBIF control surfaces: RCC device control, strap/fuse configuration, PF/EPF virtualization state, GDC doorbell routing, and a PCI config-space image for `EPF2`.

Important symbol groups:
- `RCC_DEV0_0_*`: runtime RCC controls for bus behavior, power/link handling, margining, peer FB offsets, GPU-IOV, host bus numbering, and link state. Notable areas are `RCC_BUS_CNTL`, `RCC_FEATURES_CONTROL_MISC`, `RCC_CMN_LINK_CNTL`, and the peer/host/IOV enable fields.
- `RCC_DEV0_EPF0_GFXMSIX_*`: MSI-X vector address/data/control and PBA bits for EPF0, exposing how interrupts are wired at the register level.
- `RCC_STRAP0_*`: strap/fuse-style boot configuration, including Gen3/4/5 disable flags, GPUIOV enablement, ASPM/LTR/power-break timing, ARI/ACS/AER/ATS/PASID/atomic capabilities, BAR sizing, SR-IOV settings, DOE, and port/function IDs. These read like hardware capability/default-policy encodings rather than dynamic policy code.
- `BIF_BX_PF0_*`: PF-side runtime state such as bus-master-enable fault tracking, atomic error logging, doorbell GPA aperture control, HDP flush request/done bitmaps, transaction pending flags, and mailbox transport/interrupt control.
- `RCC_DEV0_EPF0_RCC_*`: EPF0 RCC-local error and aperture enable bits, including doorbell access and SR-IOV function identification.
- `GDC0_*` and `GDC_S2A0_*`: GDC arbitration/power-gating knobs and a large bank of S2A doorbell-entry controls. The repeated `S2A_DOORBELL_ENTRY_n_CTRL` macros suggest per-port routing windows with enable/AWID/range/fence/drop behavior.
- `BIF_CFG_DEV0_EPF2_*`: a registerized PCI config-space model for endpoint function 2, covering standard header fields, PCI/PCIe capabilities, MSI/MSI-X, AER, PM, link/device capability/control/status, and vendor-specific enhanced capabilities.

Dependencies and integration role:
- These macros depend on corresponding register-address headers; this file only defines field encodings, not register offsets.
- Driver code using MMIO helpers will combine these masks/shifts with read-modify-write sequences. The `addressBlock:` comments act as the only structure in the file and map symbol families to hardware register windows.
- This header is effectively part of the driver-to-hardware ABI: if register programming code and these macros diverge, the driver programs the wrong bits.

Risks:
- The file is purely preprocessor data, so correctness depends entirely on exact naming and bit positions; any generation error is silent at compile time.
- Many fields are capability/security sensitive: SR-IOV, PASID, ATS, ACS, AER, atomic ops, DOE, and doorbell apertures. Misprogramming them could expose invalid access, broken isolation, or interrupt/link failures.
- Numerous reserved fields appear (`RESERVED_*`, empty strap markers, partial/incomplete families). Callers must preserve unknown bits and avoid assuming contiguous semantic coverage.
- Repetition is high across ports/functions; copy/paste use sites are error-prone if they select the wrong function/port namespace.

Study notes:
- Read by `addressBlock` first; each block corresponds to a hardware submodule.
- The naming pattern is consistent: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD__MASK`.
- For virtualization research, focus on `RCC_STRAP0_RCC_DEV0_EPF0/EPF1_*`, `RCC_IOV_FUNC_IDENTIFIER`, and the doorbell aperture controls.
- For PCIe capability emulation/config-space behavior, `BIF_CFG_DEV0_EPF2_*` is the richest part of this chunk.
- This is only a partial view of the file; conclusions should stay limited to the visible macro families.

### Chunk 6: `chunk-2538d7a2cb6d-00006-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`

This chunk is a generated-style AMDGPU NBIF register bitfield header. It defines `__SHIFT` and `_MASK` constants for fields in NBIF 6.3.1 PCIe/NBIF configuration and control registers. The visible portion is declarative only: no functions, types, includes, or executable logic appear.

Important symbol groups:

- `BIF_CFG_DEV0_EPF2_*` and `BIF_CFG_DEV0_EPF3_*`: PCI/PCIe endpoint function register fields for device 0 functions 2 and 3. These cover standard PCI config space fields, BARs, MSI/MSI-X, PM, PCIe capabilities, AER, ACS, PASID, ARI, DPA, power budget, link/device control/status, and TLP/header logging.
- `RCC_DEV0_1_*`: root/control-complex fields for VDM support, bus control, feature-control policy, link control, requester ID restore, LTR switch control, arbitration, and PCIe margining parameters.
- `RCC_EP_DEV0_1_*`: endpoint-side PCIe controls including FLR disable, unsupported-request/error reporting behavior, interrupt status/control, hidden-register decode gates for Gen2-Gen5, LTR transmit controls, straps, DPA controls, PME timing, requester ID, RX/TX behavior, and link-speed straps.
- `RCC_DWN_DEV0_1_*` and `RCC_DWNP_DEV0_1_*`: downstream-port controls for reserved/scratch registers, error reporting, hidden decode, straps, RX controls, link speed, link notifications, and LTR message capture.
- `RCC_PFC_AMDGFX*_*`: per-function controller restore/LTR/PME/AER sticky restore and auxiliary power override fields for `AMDGFX` and `AMDGFXAZ`.
- `PCIEMSIX_VECT<n>_*`: MSI-X table vector fields, repeated for visible vectors `0` through partially shown `54`, with address low/high, message data, and vector mask bit.

Dependencies are implicit: consumers need the paired register-address header for actual MMIO/config offsets, plus AMDGPU helper macros that combine register values with these masks and shifts. This file itself supplies only bit positions and masks.

Integration role: AMDGPU NBIF/PCIe code can use these constants to read, compose, or test hardware register fields without hard-coded bit arithmetic. The naming scheme encodes block, register, field, and whether the value is a shift or mask, making it suitable for low-level register programming, diagnostics, and generated register access paths.

Risks and caveats:

- This is hardware ABI surface. Incorrect masks or shifts can silently program the wrong PCIe capability, interrupt, AER, BAR, power-management, or link-training field.
- Many fields are repeated across functions and blocks with near-identical names; copy/paste use can easily mix `EPF2`, `EPF3`, endpoint, downstream, or PFC variants.
- Several constants use narrower-looking masks such as `0xFFL`, `0xFFFFL`, or full `0xFFFFFFFFL`; callers must apply the matching shift/mask width and not assume all fields are 32-bit semantic values.
- The chunk starts and ends mid-file, so include guards, address definitions, and complete MSI-X vector coverage are not visible here.

Study notes: treat this file as a register map companion, not driver logic. The most useful reading pattern is by address block comment: first identify the hardware block (`BIF_CFG`, `RCC`, `RCC_EP`, `RCC_DWN`, `PFC`, `PCIEMSIX`), then the register, then the field. For compiler or tooling study, this is a stress case for macro-heavy C headers: large symbol tables, repetitive generated definitions, and ABI-sensitive constants with no type checking.

### Chunk 7: `chunk-2538d7a2cb6d-00007-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`

This chunk is a generated-style AMD NBIF 6.3.1 register bitfield header. It defines C preprocessor constants for register field shifts and masks, intended for low-level GPU/PCIe register programming in the AMD DRM driver. The visible region is data-only: no functions, structs, includes, or executable logic.

Important symbols are repeated `*_SHIFT` and `*_MASK` macros. The first large block covers MSI-X table vector fields `PCIEMSIX_VECT54` through `PCIEMSIX_VECT255`, with each vector exposing `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL`. The common layout is `MSG_ADDR_LO` shifted by `0x2` with mask `0xFFFFFFFC`, full-width high address and message data masks, and a one-bit `MASK_BIT` control mask.

The chunk then defines several NBIF address blocks. `nbif_rcc_pfc_usb_RCCPFCDEC` and `nbif_rcc_pfc_pd_controller_RCCPFCDEC` provide parallel PFC register fields for LTR control, PME restore state, sticky PCIe error restore status, saved TLP header words, TLP prefix, and auxiliary power override. `RCC_PFC_*_LTR_CNTL` splits a 32-bit value into snoop and non-snoop latency values/scales plus requirement bits. Sticky restore macros expose PCIe error categories such as poisoned status, completion timeout, completion abort, unexpected completion, malformed TLP, ECRC, unsupported request, and advisory nonfatal.

`nbif_pciemsix_0_usb_MSIXPDEC` defines `PCIEMSIX_PBA_0` through `_7`, each a full 32-bit pending-bit array slice. `nbif_rcc_shadow_reg_shadowdec` exposes shadow command/configuration fields like `IOEN_UP`, `MEMEN_UP`, BAR shadow values, bridge control bits, and `SUC_INDEX`/`SUC_DATA`. `nbif_bif_swus_SUMDEC` similarly provides `SUM_INDEX`, `SUM_DATA`, and `SUM_INDEX_HI`.

The final visible block, `nbif_rcc_strap_rcc_strap_internal`, defines many strap fields for `RCC_STRAP1_RCC_DEV0_PORT_STRAP0` through `STRAP14`, covering device/vendor/subsystem IDs, ARI/ACS/AER support, MSI/MSI mapping, power management, LTR, OBFF, atomic operations, ECRC, PCIe generation support up to Gen5, lane equalization presets, link speed, payload/link width capability, power budget bytes, routing reset timing, alternate protocol metadata, DOE, and related PCIe feature flags. Comments for DEV1 and DEV2 strap registers appear without visible field macros in this chunk. The chunk ends mid-definition at `RCC_STRAP1_RCC_BIF_STRAP0__STRAP_GPUIOV_EN__SHIFT`, so the BIF strap block is incomplete here.

Dependencies are implicit: users of this header must combine these masks and shifts with matching register offset definitions from companion ASIC register headers. The macros are designed for register read/modify/write helpers elsewhere in the AMDGPU driver, but those helpers are not visible in this chunk.

Integration role: this file acts as an ABI/hardware contract layer between driver code and NBIF/PCIe hardware registers. Correct masks and shifts are critical because they encode hardware bit positions directly. The MSI-X, PFC, shadow, SUM, and strap blocks are likely consumed by code configuring PCIe capabilities, interrupt routing, power-management behavior, and hardware capability exposure.

Risks: the file is highly repetitive and likely generated, so manual edits are error-prone. A single wrong mask, shift, or register-family prefix could silently corrupt unrelated bits in hardware registers. The chunk begins and ends in the middle of definitions, so conclusions about file guards, includes, generator provenance, and complete register coverage cannot be made from this view. Several masks use `L` suffixes; consumers should be aware of C integer width/sign behavior, especially if values are promoted on unusual build targets.

Study notes: read these macros by register, not by line. For any field, the usable value is normally extracted with `(reg & FIELD_MASK) >> FIELD_SHIFT` and written by shifting a value into the mask. The repeated MSI-X vector pattern is a good anchor for understanding table layout, while the strap blocks are best treated as hardware capability defaults/configuration straps rather than ordinary runtime state.

### Chunk 8: `chunk-2538d7a2cb6d-00008-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h` (chunk)

This chunk is a generated bitfield-definition header for NBIF 6.3.1 registers. It exposes `__SHIFT` and `__MASK` macros for packing/unpacking 32-bit MMIO register fields; there is no executable logic here. The visible portion centers on three areas: strap/config registers (`RCC_STRAP1_*`), reset/power/interrupt control (`nbif_bif_rst_bif_rst_regblk`), and miscellaneous datapath/perf/error controls (`nbif_bif_misc_bif_misc_regblk`).

Important symbols and configuration:
- `RCC_STRAP1_RCC_BIF_STRAP0..6` describe top-level NBIF/PCIe strap state: link generation disables (`GEN3/4/5`), PHY speed enables (`16GT`, `32GT`), power-break behavior, ASPM/L1 timers, virtualization/partition capability, strap validity, and strap write/reload behavior.
- `RCC_STRAP1_RCC_DEV0_EPF*` and `RCC_DEV0_EPF*` macros define per-function endpoint straps for device 0, functions `F0..F6`: PCI IDs, class/subclass, SR-IOV, PASID, ATS/AER/ACS, MSI/MSI-X, BAR sizing, FLR, PM/D-state, atomic/DOE/aux-power support, and reset timing.
- Reset block macros such as `HARD_RST_CTRL`, `RSMU_SOFT_RST_CTRL`, `SELF_SOFT_RST`, `SELF_SOFT_RST_2`, `BIF_RST_MISC_CTRL*`, `DEV0_PF*_FLR_RST_CTRL`, and `DEV0_PF*_D3HOTD0_RST_CTRL` define which domains reset, sticky-reset behavior, grace timers, dummy-response modes, and link-reset protection.
- Interrupt/status pairs like `BIF_INST_RESET_INTR_{STS,MASK}`, `BIF_PF_FLR_INTR_{STS,MASK}`, `BIF_D3HOTD0_INTR_{STS,MASK}`, `BIF_POWER_INTR_{STS,MASK}`, and `BIF_PF_DSTATE_INTR_{STS,MASK}` expose PF/link/power transition events.
- Misc block controls include `OUTSTANDING_VC_ALLOC`, `BIFC_MISC_CTRL0/1/2`, `BIFC_GSI_CNTL`, `BIFC_HSTARB_CNTL`, `BIFC_THT_CNTL`, `BIFC_DMA_ATTR_OVERRIDE_DEV0_F*`, `BIFC_DMA_ATTR_CNTL2_DEV0`, `NBIF_PGMST_CTRL`, `NBIF_PG_MISC_CTRL`, and `NBIF_INTX_DSTATE_MISC_CNTL`; these tune arbitration, VC crediting, DMA request attributes, SMN/GSI/SDP behavior, power-gating, interrupt behavior, and reset-time datapath handling.
- Perf/error visibility is provided by `BIFC_PERF_CNTL_{0,1}` plus counter value registers, BME error logs (`BIFC_BME_ERR_LOG_LB`, `BIFC_RCCBIH_BME_ERR_LOG0`), PASID/atomic error logs (`BIF_PASID_ERR_LOG`, `BIF_ATOMIC_ERR_LOG_DEV0_F*`), and MP4-specific DMA error logging.

Dependencies and integration role:
- This header is meant to be included by AMD GPU driver code that already knows the register addresses; the chunk only provides field positions/masks, not offsets or accessors.
- It is ABI/tooling-relevant because these constants define the exact hardware programming contract for NBIF 6.3.1: PCIe capability exposure, VF/PF feature enablement, reset semantics, power-state transitions, and diagnostic registers.

Risks:
- Version coupling is strict: using these masks with a different ASIC/register layout would silently program wrong bits.
- The file is macro-heavy and repetitive; copy/paste or generation errors would be hard to spot in review.
- Many fields are `RESERVED_*` or policy-sensitive enables/disables; writing them incorrectly can affect link training, SR-IOV/PASID exposure, reset propagation, or power-management behavior.
- Per-function duplication (`F0..F6`) increases the chance of function-specific skew in caller code.

Study notes:
- Read this chunk as a field catalog, not code flow.
- The main naming pattern is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD__MASK`.
- Start from the address block comments to mentally group registers: strap definition, reset block, then misc/perf/error block.
- For driver call sites, expect these macros to be paired with register-offset headers and common bitfield helpers when composing MMIO writes.

### Chunk 9: `chunk-2538d7a2cb6d-00009-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`

Partial generated-style AMDGPU ASIC register bitfield header for NBIF 6.3.1. This chunk defines `#define` constants for register field shifts and masks, grouped by register comments and `addressBlock` comments. It contains no functions, types, or control flow; its role is to provide compile-time constants used by driver code to read, write, mask, and compose MMIO/SMN/PCIe register values.

Important symbol patterns:
- Every field appears as `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- Masks are 32-bit hex constants with `L` suffix, commonly full-width (`0xFFFFFFFFL`), byte/nibble fields, or single-bit flags.
- Repeated per-function/per-VF fields are encoded explicitly, e.g. `VF0` through `VF30`, PCIe functions `F0` through `F7`, virtual channels `VC0` through `VC7`, and scratch registers `0` through `15`.

Main register areas visible:
- PASID error handling: `BIF_PASID_ERR_CLR` clears per-function PASID errors for device 0 functions F0-F6.
- Virtual wire controls: `NBIF_VWIRE_CTRL`, `NBIF_SMN_VWR_*`, and `NBIF_SDP_VWR_*` configure SMN/SDP virtual-wire disable, reset override/default, trigger, write-trigger, and voltage-change behavior.
- Clock/power/perf controls: `NBIF_MGCG_CTRL_LCLK`, `NBIF_DS_CTRL_LCLK`, `BIFC_EARLY_WAKEUP_CNTL`, `NBIF_PERF_COM_COUNT_ENABLE`, `NBIF_BX_PERF_CNT_FSM`, and perf counter high-half registers define clock gating, deep sleep, early wake, and performance counter fields.
- SMN master controls: `SMN_MST_CNTL0`, `SMN_MST_EP_CNTL1`, and `SMN_MST_EP_CNTL2` configure arbitration, zero-byte-enable behavior, posted-mask enable, and multi-transaction-ID behavior.
- BIFC/SDP/GMI pool credits and arbitration: `BIFC_*_POOLCRED_ALLOC`, `BIFC_A2S_*`, and tag allocation registers expose virtual-channel credit allocation, weighted round-robin fields, chaining, reorder, bypass, and tag minimums.
- RAS block: `BIFL_RAS_CENTRAL_*`, `BIFL_RAS_LEAF{0..3}_{CTRL,STATUS}`, `BIFL_IOHUB_RAS_IH_CNTL`, and `BIFL_RAS_VWR_FROM_IOHUB` describe error event, poison, parity, timeout, interrupt, egress-stall, and MCA logging bits.
- PCIe RCC downstream/downport/endpoint blocks: `RCC_DWN_*`, `RCC_DWNP_*`, `RCC_EP_*`, and `RCC_DEV*` cover PCIe error reporting, AER timers, LTR, FLR, link speed straps, hidden config decode, bus control, requester IDs, DPA capability/substate power allocation, PME service, TPH, PASID error ignore controls, and margining parameters.
- BIF BX system/register aperture: `BIF_BX1_PCIE_INDEX/DATA`, BIOS/SBIOS/driver/FW scratch registers, MMIO CAM mapping, PF MM/RSMU indirect access, scratch, interrupt, BACO, ring buffer, mailbox, pad controls, save/restore, and S5 dummy/memory-power controls.
- SR-IOV/PF/VF controls: `BIF_BX1_VF_REGWR_EN`, `BIF_BX1_VF_DOORBELL_EN`, `BIF_BX1_VF_FB_EN`, corresponding status registers, and `BIF_BX_PF1_*` doorbell/GPA aperture and HDP flush controls.

Dependencies and integration:
- This header depends only on the C preprocessor and is intended to be included by AMDGPU low-level register access code alongside matching address headers.
- It likely pairs with register-offset definitions elsewhere; this file only provides bit positions and masks, not register addresses.
- Driver code will typically use these constants with read-modify-write helpers, e.g. masking a register value with `*_MASK` and shifting by `*_SHIFT`.

Risks:
- Because this is hardware ABI-like data, any incorrect mask or shift can silently program the wrong register bits.
- Several registers expose clear/status pairs where writing the wrong bit can clear diagnostics or alter interrupt state.
- SR-IOV, doorbell, FB, and register-write enable fields are security-sensitive: incorrect use can expose PF/VF access or break isolation.
- Power-management fields such as BACO, deep sleep, link down, LTR, and clock gating can cause hangs or resume failures if changed without matching hardware sequencing.
- This chunk starts mid-definition and ends mid-line at `BIF_BX_PF1_GPU_HDP_FLUSH_REQ__RSVD_ENG0__SHIFT`, so conclusions are limited to the visible portion.

Study notes:
- Treat this as generated register metadata, not hand-authored logic.
- When studying call sites, search for the register prefix, not only the full macro name; many call sites combine address macros from a paired header with these mask/shift macros.
- For bitfield correctness, verify that `(mask >> shift)` has the expected field width before using a value.
- Pay special attention to fields with side effects: `*_CLR`, `*_CLEAR`, `*_TRIG`, `*_ENABLE`, `*_DIS`, `*_STATUS`, ring-buffer pointers, BACO power bits, and interrupt controls.

### Chunk 10: `chunk-2538d7a2cb6d-00010-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`

This chunk is a partial view of an AMD GPU NBIF 6.3.1 register bitfield mask/shift header. It defines preprocessor constants for extracting or programming fields in MMIO/SMN-style hardware registers: each register field generally has a `__SHIFT` and `__MASK` macro.

Important symbol families visible here include:

- `BIF_BX_PF1_GPU_HDP_FLUSH_REQ/DONE`: per-engine HDP flush request/completion bits for `CP0..CP9`, `SDMA0..SDMA1`, and reserved engine bits through bit 31.
- `BIF_BX_PF1_MAILBOX_*` and `BIF_VMHV_MAILBOX`: transmit/receive mailbox payload words, valid/ack bits, and interrupt enables.
- `RCC_STRAP2_RCC_BIF_STRAP*`: PCIe/NBIF strap configuration for link generations, ROM/VGA behavior, GPUIOV, SWUS, ASPM/LTR, power break timing, Gen5/32GT capability, partition capability, and production mode.
- `RCC_STRAP2_RCC_DEV0_PORT_STRAP*`: downstream port identity and PCIe capabilities, including ACS/AER/ARI, MSI, payload/link width, equalization presets, power budgeting, atomic ops, TPH, 10-bit tags, alternate protocol, DOE, RTR timing.
- `RCC_STRAP2_RCC_DEV0_EPF0/EPF1_STRAP*`: endpoint function strap fields for device/vendor IDs, SR-IOV, PASID/ATS/ACS/AER, MSI/MSI-X, FLR, PME, BAR sizing, doorbell aperture sizing, VF mapping, class code, RTR timings.
- `GDC_DMA_SION_*` and `GDC_HST_SION_*`: SION credit/burst/timeslot programming for client lanes/classes. Most visible fields are full 32-bit halves of 64-bit values.
- `GDC1_*`: GDC block controls for SHUB register protection, queue FIFO arbitration, MGCG/FGCG clock gating, S2A arbitration, early wakeup, power gating, and ATDMA weighted arbitration.
- `GDCSOC_RAS_*`: RAS error response controls, central status, leaf controls/status, MCA logging enables, poison/parity/timeout/error-event controls, and ATHUB dummy-chain/error action knobs.
- `SHUB_*_RST`: reset controls for PF FLR, link reset, hard/soft reset domains, SDP port resets, and reset timing.
- `GDC_S2A1_S2A_DOORBELL_ENTRY_0..15_CTRL`: repeated doorbell port configuration with enable, AWID, fence, range offset/size, 64-bit support disable, drop enable, and high address nibble fields.
- `A2S_*`: A2S static VC, write-chain controls, WRR weights, response priority, and tag allocation fields.
- `BIF_BX_DEV0_EPF0_VF0_*`: VF0 BME status, atomic error logging/clear bits, doorbell GPA aperture base/control, HDP coherency flush controls, and VF HDP flush request/done bits.

Dependencies are purely preprocessor-level: this header exposes constants but no functions, types, includes, or runtime logic in the visible chunk. It is intended to be included by AMDGPU/NBIF code that already knows register addresses and uses these masks/shifts with register read/write helpers.

Integration role: this file is ABI/binary-tooling-relevant because the macro values encode hardware register layouts. Driver code can combine `*_MASK` and `*_SHIFT` to compose register values or decode status bits. The repeated PF/VF, port, SION, RAS, reset, and doorbell definitions suggest it supports low-level initialization, virtualization/SR-IOV setup, error handling, power management, and reset flows for this ASIC block.

Risks:

- Incorrect mask/shift values can silently program the wrong hardware field.
- Reserved fields are named and masked in many places; writing them without hardware guidance may be unsafe.
- Several registers have clear/status pairs or write-one-to-clear-looking fields, such as `CLEAR_*`; misuse could lose diagnostics.
- Doorbell and BAR/aperture fields affect MMIO/GPA routing, so wrong values can expose, drop, or misroute traffic.
- The chunk begins and ends mid-file, so surrounding include guards, register address definitions, helper macros, and remaining fields are not visible.

Study notes: treat this as generated hardware description data, not hand-authored logic. When reading call sites, look for paired address headers and AMDGPU helpers that use names like `REG_SET_FIELD`, `REG_GET_FIELD`, or raw mask/shift operations. For debugging, group macros by address block comment first, then by register, because the same field patterns repeat across PF/VF/function/port instances.

### Chunk 11: `chunk-2538d7a2cb6d-00011-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`

This chunk is part of an AMDGPU NBIF 6.3.1 ASIC register shift/mask header. It contains C preprocessor constants for bitfield positions (`__SHIFT`) and bit masks (`_MASK`) used when reading or writing NBIF/BIF/RCC registers for SR-IOV virtual functions.

Important visible register groups:

- `BIF_BX_DEV0_EPF0_VF*_BIF_BME_STATUS`: DMA/BME-low status and clear bits.
- `BIF_BX_DEV0_EPF0_VF*_BIF_ATOMIC_ERR_LOG`: unsupported/invalid PCIe atomic operation error flags plus clear bits.
- `BIF_BX_DEV0_EPF0_VF*_DOORBELL_SELFRING_GPA_APER_*`: high/low base and control fields for doorbell self-ring GPA aperture, including enable, mode, and size.
- `BIF_BX_DEV0_EPF0_VF*_HDP_*_COHERENCY_*`: one-bit HDP register/memory flush, flush-only, and invalidate-only controls.
- `BIF_BX_DEV0_EPF0_VF*_GPU_HDP_FLUSH_REQ` and `GPU_HDP_FLUSH_DONE`: 32-bit per-engine flush request/done fields for `CP0..CP9`, `SDMA0..SDMA1`, and reserved engines `RSVD_ENG0..19`.
- `BIF_BX_DEV0_EPF0_VF*_BIF_TRANS_PENDING`: master/slave transaction pending flags.
- `BIF_BX_DEV0_EPF0_VF*_MAILBOX_*`: 4-DW transmit/receive message buffers, mailbox valid/ack control bits, interrupt enables, and compact `BIF_VMHV_MAILBOX` fields.
- `BIF_BX_DEV0_EPF0_VF*_MM_INDEX`, `MM_DATA`, `MM_INDEX_HI`: indirect MMIO index/data access fields.
- `RCC_DEV0_EPF0_VF*_RCC_*`: RCC error log, doorbell aperture enable, config memory size/reserved, and IOV function identifier fields.
- `RCC_DEV0_EPF0_VF*_GFXMSIX_*`: MSI-X vector address/data/control fields for vectors 0-3 and pending-bit array bits.

The chunk is heavily repetitive across virtual functions `VF0` through visible `VF8`. Most VF blocks share identical field layouts, with only the VF number embedded in the macro name. This suggests generated register metadata rather than hand-authored logic.

Dependencies are purely preprocessor-level: consumers need the matching register address header or register accessor code to pair these masks/shifts with actual MMIO register offsets. This file itself defines no functions, types, storage, includes, or runtime behavior.

Integration role: AMDGPU driver code can use these constants to construct register values, isolate status bits, clear latched error flags, program virtual-function doorbell/mailbox/MSI-X state, and poll GPU/HDP flush completion without embedding magic numbers directly in driver logic.

Risks and caveats:

- The chunk starts mid-definition and ends mid-`VF8_BIF_ATOMIC_ERR_LOG`, so this is not a complete file view.
- The constants are hardware ABI: changing names, shifts, or masks would break register programming.
- Many masks use `L` suffix and full-width values like `0x80000000L`/`0xFFFFFFFFL`; consumers should avoid signedness surprises in expressions.
- Repetition across VFs makes copy/paste or generator errors easy to miss; validation should compare same-field masks across VF blocks.
- Reserved engine fields are exposed as masks, but visible code gives no semantics for using them.

Study notes: treat this as machine-generated register-field data. Learn the naming pattern first: `BLOCK__FIELD__SHIFT` gives the bit offset, while `BLOCK__FIELD_MASK` gives the bit mask. For multi-bit fields, shift and mask must be used together; for one-bit flags, the mask alone is often enough for testing or setting.

### Chunk 12: `chunk-2538d7a2cb6d-00012-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`

This chunk is a generated AMD GPU register bitfield mask/shift header for NBIF 6.3.1, specifically a repeated SR-IOV virtual-function register layout covering VF8 through VF15. It defines C preprocessor constants only; there are no functions, types, storage, or executable logic in the visible slice.

Important symbols are register-field macros following the pattern:

- `BIF_BX_DEV0_EPF0_VF<n>_<REGISTER>__<FIELD>__SHIFT`
- `BIF_BX_DEV0_EPF0_VF<n>_<REGISTER>__<FIELD>_MASK`
- `RCC_DEV0_EPF0_VF<n>_<REGISTER>__<FIELD>__SHIFT`
- `RCC_DEV0_EPF0_VF<n>_<REGISTER>__<FIELD>_MASK`

The visible registers are repeated per VF and include BIF status/error fields, doorbell aperture controls, HDP coherency flush controls, GPU HDP flush request/done bitmaps, transaction-pending status, mailbox transfer/receive buffers, VM/HV mailbox fields, indirect MM index/data registers, RCC SR-IOV/error config, and GFX MSI-X vector programming fields.

Key configuration encoded here includes:

- `BIF_BME_STATUS`: tracks `DMA_ON_BME_LOW` and has a clear bit at bit 16.
- `BIF_ATOMIC_ERR_LOG`: logs unsupported-request atomic conditions for opcode, reqen low, length, and non-relaxed ordering, with corresponding clear bits at bits 16-19.
- `DOORBELL_SELFRING_GPA_APER_*`: 64-bit aperture base split into low/high full-width masks plus enable/mode/size fields in control.
- `GPU_HDP_FLUSH_REQ` and `GPU_HDP_FLUSH_DONE`: 32-bit engine bitmaps for `CP0`-`CP9`, `SDMA0`/`SDMA1`, and `RSVD_ENG0`-`RSVD_ENG19`.
- `MAILBOX_*`: four 32-bit transmit and receive message buffer dwords plus valid/ack bits and interrupt enables.
- `BIF_VMHV_MAILBOX`: compact VM/hypervisor mailbox with interrupt enables, 4-bit transmit/receive data fields, valid bits, and ack bits.
- `MM_INDEX`, `MM_DATA`, `MM_INDEX_HI`: indirect MMIO access fields, including `MM_APER` in bit 31.
- `RCC_*`: SR-IOV-related error status, doorbell aperture enable, memory size/reserved config, function identifier, and `IOV_ENABLE`.
- `GFXMSIX_VECT0`-`VECT3`: MSI-X address low/high, message data, and per-vector mask bit; `GFXMSIX_PBA` exposes pending bits 0 and 1.

Dependencies are purely preprocessor-level. Consumers elsewhere in the AMD DRM driver can include this header to build register values or extract fields without hardcoding bit positions. This file likely pairs with an address-definition header for register offsets; this slice only provides masks/shifts, not addresses or access helpers.

Integration role: the header is ABI/binary-tooling-relevant because these constants describe hardware register layout. Driver code using these macros must match the ASIC’s register specification exactly; incorrect masks or shifts would cause wrong MMIO writes, broken SR-IOV VF behavior, mailbox protocol failures, MSI-X misprogramming, or cache/HDP flush synchronization bugs.

Risks and notes:

- The chunk begins mid-token with `define ...` missing `#`, and ends truncated at `#define BIF_BX_DEV0_EPF0_`; those are chunk-boundary artifacts and should not be treated as complete source defects from this view alone.
- The visible content is highly repetitive across VF8-VF15. Copy-generation consistency is important; manual edits would be error-prone.
- Masks use `L` suffixes, including `0x80000000L`. On typical kernel targets this is intended for 32-bit register masks, but signedness assumptions should be handled carefully by consumers.
- Reserved engine bits are exposed as named masks; code should avoid assigning semantics to `RSVD_ENG*` fields unless another visible source defines them.
- Study this file as a register schema, not as driver behavior. The meaningful behavior lives in include users that combine these masks with register offsets and MMIO read/write helpers.

### Chunk 13: `chunk-2538d7a2cb6d-00013-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`

This chunk is a generated-style AMDGPU NBIF register field mask/shift header. It defines C preprocessor constants for bit positions and masks of NBIF/BIF/RCC registers, primarily for SR-IOV virtual functions `VF15` through `VF23`. The visible slice starts mid-`VF15` mailbox definitions and ends mid-`VF23_GPU_HDP_FLUSH_DONE`, so it is only a partial view of the file.

Important symbols are all `#define` register-field constants following the pattern:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

The visible register groups repeat per VF:

- `BIF_BX_DEV0_EPF0_VF*_BIF_BME_STATUS`: DMA/BME-low status and clear bits.
- `BIF_BX_DEV0_EPF0_VF*_BIF_ATOMIC_ERR_LOG`: unsupported/invalid atomic operation flags plus clear bits.
- `DOORBELL_SELFRING_GPA_APER_*`: high/low base and aperture control fields for doorbell self-ring GPA aperture setup.
- `HDP_REG_COHERENCY_FLUSH_CNTL` / `HDP_MEM_COHERENCY_FLUSH_CNTL`: one-bit HDP flush address/control fields.
- `GPU_HDP_FLUSH_REQ` and `GPU_HDP_FLUSH_DONE`: 32-bit per-engine request/done masks for `CP0`-`CP9`, `SDMA0`-`SDMA1`, and reserved engines `RSVD_ENG0`-`RSVD_ENG19`.
- `BIF_TRANS_PENDING`: master/slave transaction pending status bits.
- `MAILBOX_MSGBUF_TRN_DW*` and `MAILBOX_MSGBUF_RCV_DW*`: 32-bit message buffer payload fields.
- `MAILBOX_CONTROL` / `MAILBOX_INT_CNTL`: valid/ack handshaking and interrupt enable bits.
- `BIF_VMHV_MAILBOX`: compact VM/HV mailbox fields for transmit/receive data, valid, ack, and interrupt enable.
- `MM_INDEX`, `MM_DATA`, `MM_INDEX_HI`: indirect MMIO index/data access fields.
- `RCC_ERR_LOG`, `RCC_DOORBELL_APER_EN`, `RCC_CONFIG_MEMSIZE`, `RCC_CONFIG_RESERVED`, `RCC_IOV_FUNC_IDENTIFIER`: RCC-side SR-IOV/error/configuration state.
- `GFXMSIX_VECT[0-3]_*` and `GFXMSIX_PBA`: MSI-X vector address/data/control and pending-bit array fields.

Dependencies are entirely preprocessor-level. This header exposes numeric constants but no functions, types, includes, or runtime code in the visible chunk. It is intended to be consumed by AMDGPU register access code that composes register values using shifts and masks.

Integration role: this is ABI/hardware-interface support data for NBIF 6.3.1 register programming. Driver code can use these constants to isolate fields, set/clear status bits, configure SR-IOV VF doorbells/mailboxes, handle MSI-X vector state, and coordinate HDP flush requests. The highly repetitive VF-specific naming suggests generated register metadata rather than hand-authored logic.

Risks and cautions:

- These constants encode hardware register layout; incorrect masks or shifts can cause silent hardware misconfiguration.
- The repeated VF blocks are easy to mechanically edit incorrectly; changes should usually come from the register-generation source, not manual patching.
- Several fields use full-width masks such as `0xFFFFFFFFL`; consumers must use appropriate unsigned-width types to avoid sign/extension surprises.
- Clear bits such as `CLEAR_UR_ATOMIC_*` and `CLEAR_DMA_ON_BME_LOW` are separate from status bits and should not be confused with read-only status masks.
- This chunk is partial, so surrounding include guards, generated-file metadata, adjacent VFs, and companion address headers are not visible here.

Study notes: read this file together with the matching NBIF register address header and the AMDGPU code that uses `*_sh_mask.h` constants. The main pattern to learn is how AMDGPU separates register addresses from field masks/shifts, then uses generated symbolic names to keep hardware bit manipulation readable and ASIC-version-specific.

### Chunk 14: `chunk-2538d7a2cb6d-00014-of-00014`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`

This chunk is a register shift/mask definition header for AMD NBIF 6.3.1 GPU hardware blocks, focused on VF23 register fields. It contains only preprocessor constants, no functions or executable logic. These macros are intended to be consumed by AMD DRM kernel driver code when constructing, extracting, or testing register bitfields.

Important symbols include VF23 HDP flush completion bits for `CP0` through `CP9`, `SDMA0`, `SDMA1`, and reserved engines `RSVD_ENG0` through `RSVD_ENG19`. Each field has both `__SHIFT` and `_MASK` definitions, mapping the 32-bit register one bit at a time. The `BIF_TRANS_PENDING` fields expose master/slave pending transaction status. Mailbox definitions cover transmit and receive message buffer dwords, mailbox valid/ack control bits, interrupt enables, and a compact `BIF_VMHV_MAILBOX` layout with transmit/receive data, valid, ack, and interrupt enable fields.

The chunk also defines indirect MMIO access register fields for `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI`, including a high-bit aperture selector in `MM_INDEX`. RCC-related VF23 definitions include SR-IOV invalid access and doorbell-read error status, doorbell aperture enable, config memory size/reserved registers, and `RCC_IOV_FUNC_IDENTIFIER` with an `IOV_ENABLE` bit. MSI-X vector table fields are visible for vectors 0 through 3: address low/high, message data, per-vector mask bit, plus a pending-bit array register with two pending bits.

Dependencies are implicit C preprocessor use by AMDGPU/NBIF register access code. The file depends on callers knowing the matching register address macros elsewhere; this header only gives field layout. Integration-wise, it is ABI/binary-tooling relevant because these constants encode exact hardware register layouts. Any mismatch between mask/shift values and the silicon/register spec can break VF mailbox signaling, interrupt routing, SR-IOV behavior, transaction polling, or flush synchronization.

Risks are typical for generated hardware headers: off-by-one shifts, stale definitions for a specific ASIC revision, accidental use with the wrong VF/PF/register block, and unsafe writes that fail to preserve reserved bits. The `0xFFFFFFFFL` masks indicate full-width payload/data fields where callers must still respect register semantics. Study note: read these macros as a map from symbolic hardware field names to bit positions; pair them with the corresponding address header and driver call sites to understand actual read/write sequencing.
