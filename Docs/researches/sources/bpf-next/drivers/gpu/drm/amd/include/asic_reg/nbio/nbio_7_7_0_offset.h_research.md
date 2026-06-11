# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`
Chunk count: 13

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h/chunk-a97bb30a367d-00001-of-00013_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h/chunk-a97bb30a367d-00002-of-00013_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h/chunk-a97bb30a367d-00003-of-00013_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h/chunk-a97bb30a367d-00004-of-00013_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h/chunk-a97bb30a367d-00005-of-00013_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h/chunk-a97bb30a367d-00006-of-00013_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h/chunk-a97bb30a367d-00007-of-00013_research.md` |
| 8 | 1835008-2097152 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h/chunk-a97bb30a367d-00008-of-00013_research.md` |
| 9 | 2097152-2359296 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h/chunk-a97bb30a367d-00009-of-00013_research.md` |
| 10 | 2359296-2621440 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h/chunk-a97bb30a367d-00010-of-00013_research.md` |
| 11 | 2621440-2883584 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h/chunk-a97bb30a367d-00011-of-00013_research.md` |
| 12 | 2883584-3145728 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h/chunk-a97bb30a367d-00012-of-00013_research.md` |
| 13 | 3145728-3218389 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h/chunk-a97bb30a367d-00013-of-00013_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-a97bb30a367d-00001-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`

**Purpose:** This is an AMDGPU ASIC register-offset header for NBIO 7.7.0. The visible chunk defines preprocessor constants mapping PCI/NBIO configuration-space register names to byte offsets. It contains no executable code, types, functions, or bitfield masks in this chunk.

**Important symbols/configuration:** The header guard is `_nbio_7_7_0_OFFSET_HEADER`. Visible definitions are grouped by commented `addressBlock` names with `base address: 0x0`. Major blocks include `nbio_iohub_nb_nbcfg_nb_cfgdec`, `nbio_nbif0_bif_cfg_dev*_rc_bifcfgdecp`, endpoint-function blocks `cfgBIF_CFG_DEV0_EPF0` through `EPF6`, and PCIe physical/root-port-style blocks `cfgBIFPLR0`, `cfgBIFPLR1`, and a partial `cfgBIFPLR2`. Offsets cover PCI config header fields, PCIe capability structures, MSI/MSI-X, AER, ACS, ATS, PASID, SR-IOV, BAR resize, DPA, LTR, ARI, DLF, 16GT/32GT link capability/status, lane equalization, margining, CCIX/ESM, and GPU IOV vendor-specific registers.

**Dependencies:** This header depends only on the C preprocessor. Consumers are expected to combine these offset macros with AMDGPU register access helpers and related field/mask headers, but those users are not visible in this chunk.

**Integration role:** The file provides stable symbolic offsets for low-level driver code that reads or writes NBIO/PCIe configuration registers for this ASIC generation. Its naming convention encodes topology and function: for example `cfgBIF_CFG_DEV0_EPF0_*` targets device 0 endpoint function 0, while `cfgBIFPLR0_*` targets BIF/PCIe port logic instance 0.

**Risks:** These constants are hardware ABI-like data; incorrect offsets can cause reads/writes to the wrong PCI config locations. Several names intentionally alias the same offset depending on PCI capability mode, such as `MSI_MSG_ADDR_HI` and `MSI_MSG_DATA` both at `0x00a8`, or `MSI_MASK_64` and `MSI_PENDING` both at `0x00b0`; users must select meanings based on capability layout. The chunk ends mid-definition in `cfgBIFPLR2`, so the full header contents and final `#endif` are not visible here.

**Study notes:** Treat this as generated register-map material, not hand-authored logic. The address-block comments are the best guide for grouping. Compare repeated blocks carefully: root-complex blocks have bridge/root/slot registers; endpoint-function blocks expose BARs, MSI-X, SR-IOV, ATS/PASID, and function-specific capabilities; BIFPLR blocks add downstream/root-port features such as DPC, RP PIO, ESM, CCIX, and high-speed link controls.

### Chunk 2: `chunk-a97bb30a367d-00002-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`

Partial chunk of an AMDGPU NBIO 7.7.0 register-offset header. It is data-only C preprocessor content: `#define` symbols map hardware register/config-space names to numeric offsets, with `*_BASE_IDX` macros selecting register address spaces/apertures.

Important visible symbol groups:
- `cfgBIFPLR3_*`, `cfgBIFPLR4_*`, `cfgBIFPLR5_*`: repeated PCIe bridge/root-port config-space layouts. They cover PCI header fields, MSI/SSID, PCIe capabilities, AER, ACS, L1 PM, DPC, ESM, DLF, 16GT/32GT link capability/control/status, per-lane equalization and margining, CCIX/ESM fields.
- `regBIF_BX_PF0_*`, `regBIF_BX0_*`: NBIF/BIF indirect MMIO, RSMU, scratch registers, interrupt controls, MMIO CAM remap registers, doorbells, HDP coherency flush/invalidate controls, mailbox buffers, BACO, LUTs, ring-buffer registers, and pad controls.
- `regRCC_*`: RCC strap, endpoint/downstream PCIe, reset, GPUIOV, host/peer bus numbering, requester ID, link, LTR, and configuration aperture controls.
- `regRCC_DEV0_EPF0_0_GFXMSIX_*`: MSI-X vector table and PBA offsets.
- `regGDC0_*`: GDC/NBIF doorbell and clock/power-gating related registers under a visible `0x1400000` address block.
- `regBIF_CFG_DEV{0,1,2}_RC0_*`: root-complex PCI config views at successive visible base addresses, using word-style offsets and many aliases for subfields packed into the same dword.

Dependencies and integration role: this header has no functions or types; it is meant to be included by AMDGPU driver code and register-access helpers that combine these offsets with base-index selection. The values form a hardware/software contract for NBIO, PCIe, doorbell, MSI/MSI-X, virtualization, and error-reporting paths.

Risks:
- Duplicate offsets are intentional aliases for fields sharing one register word, for example MSI address/data fields, command/status, capability/control/status pairs, and lane fields packed multiple lanes per dword in `regBIF_CFG_*`.
- `cfgBIFPLR*` offsets and `regBIF_CFG_*` offsets use different naming/addressing conventions; mixing them would target the wrong register.
- `*_BASE_IDX` is semantically important. Losing or changing it can route access through the wrong aperture.
- The chunk starts and ends mid-file, so include guards, earlier BIFPLR definitions, and later `DEV2` symbols are not visible.

Study notes: treat this as generated register-map source, not hand-authored logic. When tracing use sites, search exact macro names and also the block prefix, since repeated layouts differ mainly by instance number. For binary/tooling work, preserve numeric values and aliases exactly; apparent redundancy is part of the hardware layout.

### Chunk 3: `chunk-a97bb30a367d-00003-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`

Purpose: this chunk is an auto-generated register-offset header for AMD NBIO 7.7.0 hardware. It defines `#define` macros mapping symbolic register names to MMIO/config-space offsets, plus paired `_BASE_IDX` macros that are uniformly `5` in this slice. The file is data-only: no functions, structs, or logic, just the address contract driver code uses to talk to hardware.

Important symbols/configuration:
- `regBIF_CFG_DEV2_RC0_*`: PCIe root-complex config-space registers and capabilities for device 2 RC0, covering MSI/MSI-X, vendor-specific caps, VC, device serial number, AER, ACS, DLF, 16GT PHY/equalization, and margining.
- `regBIF_BX1_*` and `regBIF_BX_PF1_*`: BIF/BX block registers for indirect PCIe access, BIOS scratch registers, interrupt control, doorbells, HDP flush/invalidate, ring buffer/mailbox state, GPU IOV controls, BACO, pad control, and address LUT programming.
- `regRCC_*`: RCC strap and PCIe-port control registers, split by device/port/function and by logical block (`strap`, `ep`, `dwn`, `dwnp`, `dev`). Visible groups expose bus/config control, requester ID restore, margin parameters, DPA power allocation, LTR, and link-speed control.
- `regNBIF_*`, `regBIFC_*`, `regBIF_*`: NBIF misc/reset/RAS global controls, including DMA attribute override, PASID handling, performance counters, power-gating/vwire controls, FLR/D-state reset control, and atomic error logs.
- `regSION_*`: SION arbitration/credit allocation registers for CL0/CL1/CL2 request/read-response/write-response pools.
- `regBIF_CFG_DEV0_EPF0_0_*`: endpoint function 0 PCIe config-space image for device 0 EPF0, including standard header fields, BARs, MSI/MSI-X, PCIe capability, AER, ACS/ATS/PASID/Page Request/DPA, lane equalization, and power-budgeting.
- Address-block comments are meaningful metadata here: they partition the flat macro list by hardware block and show the backing base address such as `0x10120000`, `0x10100000`, `0x10131000`, and `0x10140000`.

Dependencies:
- This header depends only on the C preprocessor.
- It is intended to be consumed by low-level driver code that already knows how to perform MMIO or PCIe config-space access using these offsets.
- Correct use also depends on companion field-definition headers elsewhere in the register-generation set, because many offsets alias multiple logical fields within the same DWORD.

Integration role:
- This file is effectively hardware ABI metadata for the DRM/AMD NBIO path. Higher-level driver code uses these names instead of raw literals when programming PCIe capabilities, managing resets/power states, handling virtualization/doorbells, or collecting error/perf state.
- The naming encodes hierarchy: block, device/port/function, and register purpose. That makes it suitable for generated code and cross-ASIC portability layers.

Risks:
- Many symbolic names share the same numeric offset because they represent different fields in one register word, for example `*_CAP_LIST`/`*_CAP`, `*_CNTL`/`*_STATUS`, or multiple lane controls packed into one address. Consumers must combine this with bitfield definitions rather than treating names as unique storage locations.
- Base addresses differ across address blocks; mixing offsets across blocks would target the wrong hardware region.
- The slice is partial and ends mid-definition at `regBIF_CFG_DEV0_EPF0_0_PCIE_MC_ENH_CAP_LIS...`, so capability coverage for this endpoint block is incomplete in the chunk.
- Because this file is table-like and repetitive, transcription or generation errors would be hard to spot manually; duplicate-address review is essential.

Study notes:
- Read it as a register map, not normal source code.
- Group by address block first, then by prefix family (`BIF_CFG`, `BIF_BX`, `RCC`, `NBIF`, `SION`) to understand subsystem ownership.
- Repeated `_BASE_IDX 5` suggests a common register-bank selector in this ASIC family, but this chunk alone does not explain semantics.
- The `BIF_CFG_DEV0_EPF0_0_*` region mirrors real PCIe config-space layout closely, which is useful if you are correlating driver behavior with PCIe spec capabilities.

### Chunk 4: `chunk-a97bb30a367d-00004-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`

This chunk is a partial view of an AMDGPU ASIC register-offset header for NBIO/NBIF PCIe configuration space on `nbio_7_7_0`. It consists entirely of preprocessor constants mapping symbolic register names to DWORD-style offsets plus matching `_BASE_IDX` constants. The visible content is likely consumed by AMDGPU register access helpers elsewhere, but no consuming code is present in this chunk.

Important symbols are the repeated `regBIF_CFG_*` macros. The chunk starts mid-definition for `DEV0_EPF0_0` PCIe extended capabilities around `0x100bc`, then covers address blocks for `DEV0_EPF1_0` through `DEV0_EPF7_0`, and begins `DEV1_EPF0_0`. Each address block comment names a hardware block and base address, for example `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp` at base `0x10141000`. Offsets increase regularly: `DEV0_EPF1_0` starts at `0x10400`, `EPF2` at `0x10800`, `EPF3` at `0x10c00`, through `EPF7` at `0x11c00`, then `DEV1_EPF0_0` at `0x12000`. All visible `_BASE_IDX` values are `5`.

The register groups mirror PCI/PCIe configuration layout: vendor/device IDs, command/status, class/revision, BARs, ROM base, capability pointers, MSI/MSI-X, PCIe capability, advanced error reporting, BAR enhanced capability, power budgeting, DPA, ACS, PASID, ARI, SR-IOV, LTR, 16GT PHY/link controls, lane equalization, lane margining, VF resize BARs, and AMD GPU IOV vendor-specific registers. Several symbols intentionally share the same offset because different fields live in the same register DWORD, such as `VENDOR_ID` and `DEVICE_ID`, `COMMAND` and `STATUS`, `DEVICE_CNTL` and `DEVICE_STATUS`, or MSI data/mask variants.

The `DEV0_EPF0_0` portion includes the richest virtualization-specific region visible here: SR-IOV registers, VF BAR registers, and AMD `GPUIOV` vendor-specific registers such as interrupt enable/status, reset control, HVVM mailbox DWORDs, framebuffer allocation registers `VF0_FB` through `VF30_FB`, and scheduler registers for `UVDSCH`, `VCESCH`, `GFXSCH`, and `UVD1SCH`. Later EPF blocks shown here are more repetitive and appear to expose mostly standard PCIe capabilities, with some differences: `EPF1` includes SR-IOV and VF resize BARs, while `EPF2` through `EPF7` in this chunk stop around ARI/PASID/ACS and do not show the larger SR-IOV/GPUIOV sections.

Dependencies are purely preprocessor-level: users include this header and refer to the macro names. There are no types, functions, includes, conditionals, or inline logic visible. The ABI/binary-tooling relevance is high because these constants encode hardware register addresses; wrong values would cause reads/writes to target incorrect PCIe/NBIO configuration registers.

Risks: the file is offset-table data, so small numeric or naming errors are hard to detect at compile time. Duplicate offsets are expected for packed fields, but accidental duplicates would look similar. The chunk is cut at both ends, starting with a dangling `T` and ending at a partial `#def`, so it cannot be treated as a complete syntactic view. Study this file by recognizing the block stride patterns, matching capability groups to PCIe capability structure, and checking any manual change against the corresponding ASIC register specification or generated source.

### Chunk 5: `chunk-a97bb30a367d-00005-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`

This chunk is a register-offset header for AMD NBIO 7.7.0 PCIe/BIF configuration space. It contains only preprocessor `#define` constants: symbolic register names mapped to numeric offsets, plus matching `_BASE_IDX` macros. The visible chunk begins mid-definition, so the first line is truncated and should not be treated as a complete macro.

Important symbols are grouped by `addressBlock` comments. Visible endpoint-function blocks include `BIF_CFG_DEV1_EPF0_0`, `BIF_CFG_DEV1_EPF1_0`, `BIF_CFG_DEV2_EPF0_0`, `BIF_CFG_DEV2_EPF1_0`, and `BIF_CFG_DEV2_EPF2_0`; visible root/port-like blocks include `BIFPLR0_0` and the start of `BIFPLR1_0`. Each block repeats PCI configuration-space style registers: IDs, command/status, class/revision, BARs, ROM base, capability pointers, power management, PCIe capability, MSI/MSI-X, vendor-specific capabilities, AER, ACS, PASID, ARI, link capability/control/status, lane equalization, 16GT/32GT PHY/link registers, margining, and power/DPA-related capabilities. `BIFPLR*` additionally exposes bridge/root-port-oriented symbols such as bus numbers, IO/memory windows, slot/root controls, root error reporting, DPC, L1 PM substate, multicast, ESM, CCIX, and high-speed equalization controls.

All visible `_BASE_IDX` constants are `5`, so consumers likely combine these offsets with an indexed register base table elsewhere. The numeric offsets are regular and encode block spacing: endpoint blocks use ranges like `0x12400`, `0x14000`, `0x14400`, `0x14800`, while `BIFPLR0_0` starts at `0x400000` and `BIFPLR1_0` at `0x400400`. Several symbols intentionally share the same offset because they name fields within the same PCI config dword, for example `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, `DEVICE_CNTL`/`DEVICE_STATUS`, and lane-control pairs.

There are no functions, structs, includes, or executable logic in this chunk. Its integration role is ABI/hardware-facing: driver code can use these symbolic names instead of hard-coded MMIO/config offsets when accessing ASIC registers. The main dependency is on external register access helpers and base-index interpretation not visible here.

Risks are mostly maintenance and correctness risks: a single wrong offset or base index can direct register accesses to the wrong hardware field; shared-offset aliases require consumers to use correct masks/shifts from companion headers; and the repeated generated structure makes manual edits error-prone. Study this file as generated hardware metadata, not as handwritten control flow. Cross-reference any use with matching mask/shift headers before interpreting bit meanings.

### Chunk 6: `chunk-a97bb30a367d-00006-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`

This chunk is a generated AMDGPU ASIC register-offset header for NBIO 7.7.0 PCIe/NBIO blocks. It contains only preprocessor constants: register symbolic names mapped to numeric offsets plus matching `_BASE_IDX` constants, all visible entries using base index `5`.

Important symbol groups visible here:

- `regBIFPLR1_0_*`, ending the BIFPLR1 PCIe root-port capability range, including ESM, DLF, 16GT/32GT link capability/control/status, PCIe margining, CCIX, and per-lane equalization/margining registers.
- `regBIFPLR2_0_*`, `regBIFPLR3_0_*`, and `regBIFPLR4_0_*`, each introduced by comments naming address blocks like `nbio_pcie0_bifplr2_cfgdecp` with base addresses `0x11102000`, `0x11103000`, and `0x11104000`.
- `regBIFP0_0_*`, `regBIFP1_0_*`, `regBIFP2_0_*`, and the start of `regBIFP3_0_*`, representing PCIe direction-port blocks with comments such as `nbio_pcie0_bifp0_pciedir_p` and base addresses from `0x11140000` upward.
- Common PCIe config-space symbols include `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, capability-list registers, MSI fields, PCIe capability registers, AER/error reporting, ACS, multicast, L1 PM substates, DPC, ESM, DLF, CCIX, and speed-specific link registers.
- Common PCIe port-control symbols include `PCIE_LC_*`, `PCIE_TX_*`, `PCIE_RX_*`, flow-control credit registers, link-state registers, strap registers, ECC controls, and error-injection registers.

Several names intentionally share the same offset because they refer to fields packed into the same register word. Examples include `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, `DEVICE_CNTL`/`DEVICE_STATUS`, `LINK_CNTL`/`LINK_STATUS`, `MARGINING_PORT_CAP`/`MARGINING_PORT_STATUS`, and many lane control/status pairs. Per-lane equalization registers are also grouped, with multiple lane symbols sharing one offset where a register holds multiple lane fields.

Dependencies are entirely compile-time: this header depends on consumers including it and using the `reg...` macros with AMDGPU register access helpers elsewhere. The chunk itself defines no types, functions, masks, shifts, or access logic. Bitfield interpretation must come from companion headers or code not visible here.

Its integration role is as a hardware ABI map between AMDGPU driver code and NBIO/PCIe register addresses. Driver code can reference stable symbolic names instead of raw offsets when programming PCIe link training, power management, error handling, DPC/AER, CCIX/ESM features, and per-port state.

Risks are typical for generated hardware headers: an incorrect offset or `_BASE_IDX` can cause reads/writes to target the wrong MMIO/register aperture. Shared offsets are not necessarily duplicates, so deduplication or renaming by hand would be unsafe. The chunk also begins and ends mid-file, so include guards, generation provenance, earlier BIFPLR definitions, and the remainder of `BIFP3_0` are not visible.

Study notes: read this file as data, not logic. The naming pattern encodes block instance, PCIe function group, and register purpose. Offsets advance regularly by block: BIFPLR2 starts at `0x400800`, BIFPLR3 at `0x400c00`, BIFPLR4 at `0x401000`; BIFP port blocks similarly step by `0x400`. This regularity is useful for checking generated consistency, but consumers should still use the macros rather than deriving addresses manually.

### Chunk 7: `chunk-a97bb30a367d-00007-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`

Partial view of a generated-style AMD NBIO 7.7.0 register offset header. This chunk is entirely C preprocessor constants: register address macros and matching `_BASE_IDX` macros, with no functions, types, includes, or executable logic visible.

Purpose: expose hardware register offsets for AMD GPU NBIO/PCIe blocks. Consumers can reference symbolic names such as `regBIFP4_0_PCIE_LC_CNTL` instead of hard-coded numeric offsets. The values are hardware-interface constants and should be treated as ABI-like data for register access and diagnostic tooling.

Important visible blocks:
- `nbio_pcie0_bifp4_pciedir_p`, base address comment `0x11144000`, with `regBIFP4_0_*` PCIe port/link-control, RX/TX credit, error-injection, strap, L1 PM substate, and flow-control registers.
- Tail of a preceding `regBIFP3_0_*` block, covering similar PCIe port/link-control and TX/RX registers around `0x410c50` to `0x410dad`.
- `nbio_pcie0_pciedir`, base address comment `0x11180000`, with `regBIF0_*` PCIe controller, debug, AER mask, link state/status, I2C, perf counters, PRBS diagnostics, software reset, CPM, SMU interrupt handshake, RX margining, TX tracking, master control/status, and fenced registers.
- `nbio_pcie1_bifplr0_cfgdecp` through partial `nbio_pcie1_bifplr3_cfgdecp`, base comments from `0x11200000` upward, defining PCIe configuration-space-like registers for root ports/layers: vendor/device IDs, command/status, bridge windows, PM/PCIe/MSI capabilities, AER, VC, ACS, multicast, L1 PM substates, DPC, ESM, data-link feature, 16GT/32GT link capability/status, margining, CCIX, and lane equalization registers.

Important symbols/configuration:
- Every visible register has a paired `*_BASE_IDX` macro, consistently set to `5`.
- Register names encode block, instance, and semantic role: e.g. `BIFPLR2_1` appears to identify a PCIe1 BIFPLR port instance, while suffixes like `LINK_STATUS_32GT` or `LANE_15_MARGINING_LANE_STATUS` identify PCIe feature areas.
- Several macro pairs intentionally share the same numeric offset because they refer to fields within the same register DWORD, e.g. `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, `LINK_CNTL`/`LINK_STATUS`, `DEVICE_CNTL`/`DEVICE_STATUS`, and many lane-control/status aliases.

Dependencies and integration role:
- The only visible dependency is the C preprocessor. This header is meant to be included by lower-level AMDGPU/NBIO code or tooling that performs indexed register reads/writes.
- It provides offsets only, not bit masks or shift definitions. Field extraction likely requires companion headers not visible in this chunk.
- The comments’ address blocks and base addresses are documentation anchors; the actual macros expose encoded offsets such as `0x420010` rather than the full commented base address.

Risks:
- Manual edits are high risk: one wrong offset or `_BASE_IDX` value can target the wrong hardware register.
- Duplicate offsets are not necessarily bugs; they often represent different named fields in one register. Deduplicating them would lose semantic names.
- Error-injection, reset, power-management, and link-training registers are present; accidental writes by consumers could destabilize PCIe links or device state.
- This chunk starts and ends mid-file, so include guards, generation comments, neighboring blocks, and complete `regBIFPLR3_1_*` coverage are not visible.

Study notes:
- Read the file as a register map, not as hand-written logic.
- Track patterns by address block: `BIFP*_0` covers PCIe port/link registers, `BIF0` covers broader PCIe controller registers, and `BIFPLR*_1` mirrors PCIe config/capability space for multiple PCIe1 logical ports.
- When debugging consumers, verify both the symbolic register macro and its `_BASE_IDX`; both are part of the access contract.

### Chunk 8: `chunk-a97bb30a367d-00008-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`

This chunk is a generated-style AMDGPU NBIO 7.7.0 register offset header. It contains preprocessor constants mapping PCIe/NBIO register names to MMIO/config-space offsets plus matching `*_BASE_IDX` selector values. There is no executable logic, only ABI-relevant hardware register definitions consumed by driver code elsewhere.

Important symbols are grouped by visible `addressBlock` comments. The first visible block continues `BIFPLR3_1`, then defines full-ish blocks for `nbio_pcie1_bifplr4_cfgdecp` at base `0x11204000`, `nbio_pcie1_bifplr5_cfgdecp` at base `0x11205000`, and several PCIe directory port blocks: `BIFP0_1` through `BIFP5`. Offsets advance in regular `0x400` logical increments for neighboring ports, e.g. `BIFP0_1_*` around `0x450000`, `BIFP1_1_*` around `0x450400`, `BIFP2_1_*` around `0x450800`, and so on.

The register families cover PCI/PCIe config capabilities and link-management surfaces: vendor/device IDs, command/status, bridge windows, MSI, SSID, PCIe capability, VC, AER, secondary PCIe caps, ACS, multicast, L1 PM substates, DPC, ESM, DLF, 16GT/32GT link registers, CCIX, lane equalization, lane margining, RX/TX credits, replay/NAK counters, and LC training/state/control registers. Many symbols intentionally alias the same offset because they refer to different fields in the same register word, such as `DEVICE_CNTL` and `DEVICE_STATUS`, or lane-pair/quad equalization controls sharing one dword.

Dependencies are purely textual C preprocessor dependencies: consumers must include this header and pair these offsets with the AMDGPU register access macros/functions and any corresponding mask/shift headers. The constant `*_BASE_IDX` is consistently `5` in this chunk, which likely selects the correct register base table entry for this NBIO instance.

Integration role is hardware binding. These definitions let AMDGPU code refer to stable symbolic names instead of raw offsets when programming PCIe root ports and link state for NBIO 7.7.0 hardware. Because the file encodes hardware ABI, even small numeric edits can change real register access behavior.

Risks: this chunk begins mid-line and ends mid-block, so the full header guard, include context, and remaining `BIFP5` definitions are not visible. Duplicate offsets are normal here and should not be deduplicated mechanically. The naming is also inconsistent in the visible tail: `BIFP0_1` through `BIFP4_1` include `_1`, while `BIFP5` drops it, which may be intentional generated naming and should not be “normalized” without checking consumers and the full generated source.

### Chunk 9: `chunk-a97bb30a367d-00009-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`

This chunk is a generated-style AMD NBIO 7.7.0 register offset header. It contains only preprocessor constants mapping symbolic register names to numeric offsets and matching `_BASE_IDX` constants, almost always `5`. The visible region covers PCIe/BIF, NBIO miscellaneous, RAS/parity, IOMMU L2A, RCC/NBIF, GDC, MSI-X, and PCI config-space-style register blocks.

Important symbol families include:

- `regBIFP5_*` and `regBIF1_*`: PCIe link, RX/TX, flow-control, link-training, strap, reset, performance counter, PRBS, and tracking registers.
- `regNB_*`, `regSB_*`, `regFASTREG_*`: NBIO northbridge/misc configuration, MMIO/DRAM windows, scratch registers, interrupt controls, trap request/response registers, and bridge config fields.
- `regPARITY_*`, `regRAS_*`, `reg*ACTION_CONTROL`, `reg*POISON*`: RAS/parity status, severity, counters, and action routing for PCIe/NBIF error conditions.
- `regL2_*`: IOMMU L2A performance, cache/TLB/hash/way controls, error rules, clock gating, page-size, and memory power-gating controls.
- `regBIF_BX2_*`, `regBIF_BX_PF2_*`, `regRCC_*`: NBIF/BIF indirect access, BIOS scratch, MMIO CAM, straps, endpoint/downstream PCIe controls, GPU IOV, VF access, doorbell, HDP coherency, mailbox, reset, BACO, and peer address mapping registers.
- `regGDC1_*`: GDC/NBIF doorbell ranges and power/clock management controls.
- `regRCC_DEV0_EPF0_1_GFXMSIX_*`: MSI-X vector table and PBA offsets.
- `regNB_NBCFG1_*`, `regBIFPLR0_2_*`: PCI configuration-space-like fields for vendor/device ID, command/status, class codes, bridge windows, PCIe capabilities, MSI, VC, AER, lane equalization, ACS, etc.

Dependencies are purely textual: users include this header to obtain symbolic offsets for register access helpers elsewhere. The header itself has no functions, types, includes, or executable logic in the visible chunk. Its integration role is ABI/hardware-facing: these constants must match the ASIC register map used by AMDGPU/NBIO code when reading or writing MMIO, indexed, SMN, PCI config, or indirect registers.

Several visible aliases intentionally share the same offset, likely representing fields packed into the same dword, such as vendor/device ID pairs, command/status pairs, DPA substate allocation fields, lane equalization pairs, and some DPA control/latency fields. Consumers must apply masks/shifts from companion headers or register definitions; these offset constants alone are insufficient for bit-level interpretation.

Risks are mostly data-integrity risks. A wrong numeric value or `_BASE_IDX` silently redirects hardware access. Repeated offsets are easy to mistake for duplicate-definition errors but may be valid packed-register aliases. The chunk begins mid-file and ends mid-definition, so include guards, surrounding address blocks, and remaining `regBIFPLR0_2_PCIE_ACS_CAP_BASE_IDX` context are not visible here. Do not treat this chunk as a complete compilable header.

Study notes: read names by address block first, then by subsystem. The comments give base-address context, while the macros expose the driver-facing register offset namespace. For debugging, group related offsets by prefix (`BIF1`, `NB`, `RAS`, `L2`, `RCC`, `BIFPLR0`) before searching call sites, because the same hardware concept appears through different decode paths and config spaces.

### Chunk 10: `chunk-a97bb30a367d-00010-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`

This chunk is a generated-style AMDGPU NBIO 7.7.0 register offset header. It defines preprocessor constants mapping PCIe/NBIO configuration-space register names to MMIO/register offsets, plus a matching `_BASE_IDX` macro for each register. The visible section is entirely macro data; there are no functions, structs, includes, conditionals, or executable logic.

Important symbols are grouped by commented `addressBlock` and `base address`. Visible groups include `nbio_pcie0_bifplr1_cfgdecp` through `nbio_pcie0_bifplr4_cfgdecp`, several reduced `nbio_pcie1_bifplr*_cfgdecp` groups, `nbio_pcie1_bifplr5_cfgdecp`, and the start of `nbio_nbif0_bif_cfg_dev0_rc_bifcfgdecp`. Macro families include standard PCI/PCIe config registers such as `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, bus/window registers, MSI, SSID, PCIe capabilities, AER logs, ACS, DPC, ESM, L1 PM substates, and 16GT/32GT link capability/control/status registers. Many logical fields share the same offset, reflecting multiple fields packed into one DWORD, e.g. `DEVICE_CNTL` and `DEVICE_STATUS`, `LINK_CNTL` and `LINK_STATUS`, or lane-pair equalization controls.

All visible `_BASE_IDX` values are `5`, so consumers likely combine the offset macro with AMDGPU register access helpers that require a register base index. The actual accessors and bitfield definitions are not visible in this chunk.

The integration role is low-level hardware ABI support for the AMD DRM driver: other driver code can refer to stable symbolic names instead of hard-coded offsets when programming NBIO PCIe root ports and related bridge/config blocks. The repeated `BIFPLR{n}_{m}` naming distinguishes multiple PCIe bridge/root-port instances and NBIO/PCIe block instances.

Risks are typical for generated hardware headers: a wrong offset or suffix silently targets the wrong hardware register, and shared-offset aliases can be misused if callers assume separate storage. The chunk also starts and ends mid-file, so nearby guards, generation metadata, includes, and adjacent address blocks are not visible. The final visible macro `regBIF_CFG_DEV0_RC1_PCIE_VENDOR_SPECIFIC1_BASE_IDX` is truncated in the prompt, so its value cannot be confirmed from this chunk.

Study notes: treat this as authoritative register-map data, not hand-written logic. When reading call sites, focus on how `reg...` and `reg..._BASE_IDX` are passed into AMDGPU MMIO/register accessor macros, and look for companion headers that define bit masks/shifts for these offsets.

### Chunk 11: `chunk-a97bb30a367d-00011-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`

This chunk is a generated AMDGPU NBIO 7.7.0 register-offset header. It contains preprocessor constants mapping PCIe/NBIO configuration-space register names to MMIO/register-address encodings, plus matching `_BASE_IDX` constants. The visible portion is entirely declarative: no functions, types, control flow, or runtime logic.

Important symbol patterns:

- `regBIF_CFG_DEV0_RC1_*`, `regBIF_CFG_DEV1_RC1_*`, `regBIF_CFG_DEV2_RC1_*`: root-complex PCIe config-space register offsets for devices 0-2.
- `regBIF_CFG_DEV0_EPF0_1_*`, `EPF1_1_*`, `EPF2_1_*`: endpoint-function config-space register offsets for device 0 functions 0-2.
- Every visible register has a paired `*_BASE_IDX` macro, consistently set to `5`.
- Address blocks are documented by comments, e.g. `nbio_nbif0_bif_cfg_dev1_rc_bifcfgdecp` with base address `0xfffe00042000`, then a dense list of offsets.
- Multiple symbolic names intentionally alias the same address when PCI config dwords contain multiple fields, e.g. `VENDOR_ID` and `DEVICE_ID`, `COMMAND` and `STATUS`, `DEVICE_CNTL` and `DEVICE_STATUS`, lane status/control pairs, MSI data variants, SR-IOV fields.

Covered register areas include standard PCI/PCIe configuration fields, capabilities, MSI/MSI-X, AER error reporting, virtual channel resources, lane equalization, ACS, ATS, PASID, Page Request Interface, SR-IOV, VF resizable BARs, Data Link Feature, 16GT PHY/link registers, PCIe lane margining, power budget/DPA, and AMD GPU IOV vendor-specific registers. `EPF2_1` additionally shows SATA-oriented registers such as `SBRN`, `FLADJ`, `SATA_CAP_*`, and `SATA_IDP_*`.

Dependencies are implicit C preprocessor usage only. Consumers elsewhere in the AMDGPU driver likely include this header to use stable symbolic names with register access macros. This file depends on naming conventions matching companion headers for bitfields/masks, but no such companion file is visible in this chunk.

Integration role: this header is ABI/binary-tooling-relevant in the sense that the numeric constants encode hardware register addresses for a specific ASIC block version. Driver register reads/writes against these constants must match the silicon register map exactly; incorrect values would affect PCIe setup, error handling, virtualization, power, or link-training behavior.

Risks and cautions:

- The chunk begins mid-file and ends truncated at `#define regBIF`, so surrounding include guards, license text, earlier blocks, and later definitions are not visible.
- Many macros share the same address by design; tooling that assumes one symbol per address would report false duplicates.
- Values are large hex constants, so code using narrower integer types could truncate addresses if not handled by existing register-access infrastructure.
- Manual edits are high risk. The regular spacing, naming, and repeating offset patterns indicate generated hardware-header content.

Study notes: read this as a register map, not hand-authored driver logic. The most useful structure is the address-block comment followed by a family of `reg...` and `reg..._BASE_IDX` macros. Compare device/function prefixes and offset deltas to understand how repeated PCIe config spaces are laid out across RC devices and endpoint functions.

### Chunk 12: `chunk-a97bb30a367d-00012-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`

This chunk is a partial view of an AMDGPU NBIO 7.7.0 register offset header. It defines preprocessor constants for PCIe/BIF configuration-space register offsets and their `BASE_IDX` values, mostly for `BIF_CFG_DEV0` endpoint functions `EPF3` through `EPF7`, plus `DEV1_EPF0`, `DEV1_EPF1`, and the start of `DEV2_EPF0`. The chunk begins mid-definition for `DEV0_EPF2` and ends mid-line in `DEV2_EPF0`, so the surrounding header guards/includes are not visible.

Important symbols are macro families like `regBIF_CFG_DEV0_EPF3_1_VENDOR_ID`, `regBIF_CFG_DEV1_EPF0_1_PCIE_UNCORR_ERR_STATUS`, and matching `*_BASE_IDX` macros. Register groups mirror PCI/PCIe config layout: vendor/device IDs, command/status, BARs, capability pointers, MSI/MSI-X, PCIe link/device capabilities, AER logs, DPA, ACS, PASID, ARI, power budgeting, and device-specific enhanced capabilities. `DEV1_EPF0` and `DEV2_EPF0` expose additional high-speed PCIe capability registers such as VC resources, secondary PCIe capability, lane equalization, 16GT link registers, DLF, LTR, and margining controls.

The constants encode large hexadecimal register addresses, while every visible `*_BASE_IDX` is `5`. Several symbolic names intentionally share the same offset because they represent different bitfields in the same config dword, such as `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, `DEVICE_CNTL`/`DEVICE_STATUS`, `DPA_STATUS`/`DPA_CNTL`, and lane-paired equalization controls.

Dependencies are purely preprocessor-level: this file provides numeric constants for C code elsewhere in the AMD DRM driver stack. It has no functions, types, or runtime logic in the visible chunk. Integration-wise, consumers likely use these macros with AMD register access helpers and matching bitfield-mask headers to read/write NBIO PCIe configuration registers for this ASIC generation.

Risks are mainly ABI/hardware correctness risks. A wrong offset or base index can target the wrong hardware register, causing broken PCIe configuration, error handling, power management, interrupt setup, or link training behavior. The repeated offsets are not duplicates to “clean up” without checking bitfield definitions. The file appears generated, so manual edits would be fragile unless synchronized with the register database that produced it.

Study notes: treat the naming scheme as hierarchical: `BIF_CFG` → device/function → register/capability. Compare adjacent endpoint-function blocks to understand address stride patterns: `DEV0_EPF3` starts at `0x3fff80800c00`, `EPF4` at `0x3fff80801000`, `EPF5` at `0x3fff80801400`, etc. `DEV1` and `DEV2` move to different larger address regions. This chunk is best read as hardware map data, not handwritten driver behavior.

### Chunk 13: `chunk-a97bb30a367d-00013-of-00013`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_7_0_offset.h`

This chunk is the tail of an AMDGPU NBIO 7.7.0 ASIC register-offset header. It defines preprocessor constants for PCIe/BIF configuration-space registers under `BIF_CFG_DEV2`, mostly endpoint functions `EPF1_1` and `EPF2_1`, with the end of `EPF0_1` visible first. Each register gets a `reg...` address macro and a matching `reg..._BASE_IDX` macro, consistently set to `5`.

Important visible symbols are address macros such as `regBIF_CFG_DEV2_EPF1_1_VENDOR_ID`, `COMMAND`, `STATUS`, `BASE_ADDR_1` through `BASE_ADDR_6`, PCIe capability registers, MSI/MSI-X registers, AER registers, BAR capability/control registers, power-budget/DPA registers, ACS/PASID/ARI registers, and per-lane equalization or margining registers. The address-block comments identify generated register groups and physical-ish base addresses, for example `nbio_nbif0_bif_cfg_dev2_epf1_bifcfgdecp` at `0xfffe12501000` and `epf2` at `0xfffe12502000`.

The file has no functions or runtime logic; its dependency surface is the C preprocessor and downstream AMDGPU register access code that includes this header. Integration is through symbolic register names: driver code can refer to stable ASIC-specific names while common access macros use the numeric offset plus `BASE_IDX` to select the correct register aperture/index.

Several aliases intentionally share the same numeric address, reflecting different fields within one config dword: for example `VENDOR_ID` and `DEVICE_ID`, `COMMAND` and `STATUS`, `DEVICE_CNTL` and `DEVICE_STATUS`, MSI 64-bit variants, and ACS/PASID/ARI capability/control pairs. Correct use likely requires companion shift/mask definitions from another header; this chunk only provides offsets.

Risks are mostly maintenance and hardware-correctness risks. The constants are large hex literals, so consumers must use types wide enough for these addresses. Because many logical names map to the same address, writes without proper masks can clobber adjacent fields. The file appears generated, so hand edits would be fragile and could desynchronize it from AMD register specifications. The partial chunk begins mid-definition and ends with `#endif`, so include guards and earlier register families are not visible here.
