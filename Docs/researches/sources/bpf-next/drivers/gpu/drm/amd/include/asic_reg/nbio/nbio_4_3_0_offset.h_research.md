# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`
Chunk count: 8

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h/chunk-5ef75ac41b10-00001-of-00008_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h/chunk-5ef75ac41b10-00002-of-00008_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h/chunk-5ef75ac41b10-00003-of-00008_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h/chunk-5ef75ac41b10-00004-of-00008_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h/chunk-5ef75ac41b10-00005-of-00008_research.md` |
| 6 | 1310720-1572864 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h/chunk-5ef75ac41b10-00006-of-00008_research.md` |
| 7 | 1572864-1835008 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h/chunk-5ef75ac41b10-00007-of-00008_research.md` |
| 8 | 1835008-1837937 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h/chunk-5ef75ac41b10-00008-of-00008_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-5ef75ac41b10-00001-of-00008`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`

This chunk is the beginning of an AMD GPU NBIO 4.3.0 register-offset header. It is pure preprocessor data: include guard plus `#define` constants mapping NBIO/BIF/RCC/GDC/PCIe configuration register names to offsets or absolute config-space addresses. It contains no functions, structs, inline logic, or runtime behavior.

Important symbol patterns:

- Header guard: `_nbio_4_3_0_OFFSET_HEADER`.
- Register offset macros use names like `regBIF_BX0_PCIE_INDEX`, `regRCC_DEV0_0_RCC_BUS_CNTL`, `regBIF_BX_DEV0_EPF0_VF0_MAILBOX_CONTROL`.
- Each `reg...` macro is usually paired with `reg..._BASE_IDX`, indicating which register base index/address space selector should be used by AMDGPU register access helpers.
- PCI config-space macros use `cfgPSWUSCFG0_0_*` and are absolute-looking 64-bit addresses under base `0xfffe00000000`.
- Address blocks are documented by comments such as `nbio_nbif0_bif_bx_SYSDEC`, `BIFDEC1`, `BIFDEC2`, `BIFPFVFDEC1`, `SYSPFVFDEC`, and `cfgdecp`.

The visible registers cover several NBIO-related areas: indirect PCIe index/data access, BIOS/SBIOS/driver/firmware scratch registers, interrupt controls, GFX MMIO CAM remapping, reset and bus controls, HDP coherency flush/invalidate controls, doorbell apertures, GFX address LUTs, RCC virtualization/IOV controls, peer register/framebuffer ranges, MSI-X vector tables, strap registers, GDC doorbell/status registers, and repeated per-VF register sets for VF0 through VF15.

Dependencies are implicit: this header is meant to be included by AMDGPU driver source or generated register-access headers that know how to combine a register offset with its `_BASE_IDX`. The file itself only depends on the C preprocessor. Correct use requires companion headers for bit masks/fields and driver accessors, but those are not visible in this chunk.

Integration role: this is ABI/hardware-interface source. The macro values are the contract between the driver and NBIO 4.3.0 silicon register layout. Driver code can use symbolic names instead of hard-coded offsets, while generated naming keeps register blocks, PF/VF scope, and endpoint/function identity visible.

Risks and caveats:

- Several symbols intentionally share the same offset, for example DPA substate allocation/control aliases and MSI message data variants. Consumers must rely on field definitions and access width/context, not uniqueness of offset names.
- PF and VF blocks are highly repetitive with identical offsets under different symbolic namespaces; copy/paste or generated-header drift could silently target the wrong function.
- `_BASE_IDX` is as important as the numeric offset. Using the right offset with the wrong base index can access the wrong register window.
- Config-space macros are byte-addressed-looking absolute values, unlike many `reg...` offsets that appear register-indexed; mixing access mechanisms would be dangerous.
- This chunk ends mid-definition at `cfgPSWUSCFG0_0_PCIE_MC_RCV0`, so the full header contents and closing guard are not visible here.

Study notes: treat this file as generated hardware map data. When tracing a register use, search for the exact macro name and its `_BASE_IDX` pair together. Group names encode topology: `BIF_BX` for bus interface, `RCC` for root/config control, `EPF` for endpoint physical function, `VF<n>` for virtual functions, and `GFXMSIX` for MSI-X table entries.

### Chunk 2: `chunk-5ef75ac41b10-00002-of-00008`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`

This chunk is a generated-style register offset header for AMD NBIO 4.3.0. It contains only `#define` constants mapping symbolic register names to absolute configuration/MMIO addresses. There are no functions, structs, includes, or guards visible in this partial view.

Important symbol groups visible here:

- `cfgPSWUSCFG0_0_*`: tail of a PCIe capability/config block, including multicast, LTR, ARI, data link feature, 16GT/32GT link, lane equalization, and margining registers.
- `cfgBIF_CFG_DEV0_RC0_*`: root-complex-like PCI config space at base `0xfffe10100000`, including standard PCI header fields, PM capability, PCIe capability, MSI, SSID, VC, device serial number, AER, ACS, data-link feature, 16GT/32GT, equalization, and margining registers.
- `cfgBIF_CFG_DEV0_EPF{0..3}_0_*`: endpoint function config spaces starting at `0xfffe10200000`, `0xfffe10201000`, `0xfffe10202000`, and `0xfffe10203000`. EPF0/EPF1 include broader capability coverage such as BAR enhanced capability, power budget, DPA, ACS, PASID, multicast, LTR, ARI, SR-IOV, VF resize BAR, and high-speed link/margining controls. EPF2/EPF3 show a smaller visible set ending around ARI-related registers in this chunk.
- `cfgBIF_CFG_DEV0_EPF0_VF{0..11}_0_*`: virtual-function PCI config-space aliases beginning at `0xfffe10300000` with `0x1000` spacing per VF. VF blocks repeat standard PCI header, PCIe capability, MSI/MSI-X, vendor-specific, AER, TLP prefix logs, and ARI registers. The chunk ends mid-definition in VF11.
- `cfgPCIE_INDEX`, `cfgPCIE_DATA`, `cfgSUM_INDEX`, `cfgSUM_DATA`, `cfgSUC_INDEX`, `cfgSUC_DATA`: indexed register access windows.
- `cfgBIOS_SCRATCH_*`, `cfgSBIOS_SCRATCH_*`, `cfgDRIVER_SCRATCH_*`, `cfgFW_SCRATCH_*`: scratch registers for firmware/BIOS/driver communication.
- `cfgBIF_*`, `cfgRCC_*`, `cfgEP_PCIE_*`, `cfgDN_PCIE_*`: NBIF/BIF/RCC/endpoint/downstream control, strap, reset, interrupt, BACO, doorbell, mailbox, HDP flush/coherency, GPUIOV, peer, bus-number, and link-control registers.
- `cfgRCC_DEV0_EPF0_GFXMSIX_*`: MSI-X vector table-like register set for EPF0 graphics vectors plus PBA.
- `cfgSHADOW_*`: shadow PCI config registers at `0xfffe30000000`.

Dependencies are implicit: this header is meant to be included by AMDGPU/NBIO driver code that needs symbolic register offsets. Bit definitions, accessors, and register semantics are not present in this chunk and must come from other headers or call sites.

Integration role: it provides the raw ABI between the driver and ASIC register layout. The naming convention encodes hardware block, device/function/VF identity, and register purpose, allowing driver code to avoid hard-coded numeric addresses when programming PCIe/NBIO features.

Risks and study notes:

- Many constants exceed 32 bits, for example `0xfffe1030a328`; users must avoid truncating them through 32-bit register-address types unless the access path intentionally expects a reduced offset.
- Some constants are byte or halfword aligned, not always 32-bit aligned, such as `*_INTERRUPT_PIN`, `*_ARI_CNTL`, and lane equalization byte offsets. Access width matters.
- Several names intentionally alias the same address, for example MSI 32-bit/64-bit layout fields like `MSI_MSG_ADDR_HI` and `MSI_MSG_DATA`, or `MSI_MASK_64` and `MSI_PENDING`. Consumers must choose the alias matching the configured capability layout.
- The visible file is highly repetitive and likely generated; manual edits would be error-prone. Validation should compare against the hardware register database/source generator rather than relying on visual review.
- Because the chunk starts and ends mid-file, include guards, license, earlier blocks, later VF definitions, and any generated metadata are not visible.

### Chunk 3: `chunk-5ef75ac41b10-00003-of-00008`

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

### Chunk 4: `chunk-5ef75ac41b10-00004-of-00008`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`

This chunk is a generated-style AMD GPU register offset header for NBIO 4.3.0 BIF/PCIe configuration space. It contains only C preprocessor `#define`s, no functions or executable logic.

The visible region maps `BIF_CFG_DEV0_EPF0` virtual function PCI config registers. It starts mid-`VF0`, then covers `VF1` through most of `VF15`, ending truncated at `regBIF_CFG_DEV0_EPF0_VF15_PCIE_VENDOR_SPECIFIC_ENH_CAP_LIST`. Each address block comment names a VF-specific block such as `nbio_nbif0_bif_cfg_dev0_epf0_vf1_bifcfgdecp` and gives a base address from `0x10161000` through `0x1016f000`.

Important symbols follow a strict pattern:

- `regBIF_CFG_DEV0_EPF0_VF<N>_<REGISTER>` gives a register offset, e.g. `VF1_VENDOR_ID` at `0x18400`, `VF2_VENDOR_ID` at `0x18800`, continuing in `0x400` macro-offset steps per VF.
- `regBIF_CFG_DEV0_EPF0_VF<N>_<REGISTER>_BASE_IDX` is consistently `5` in the visible chunk.
- Many symbols intentionally share the same offset because they represent fields in the same PCI config dword: `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, `DEVICE_CNTL`/`DEVICE_STATUS`, MSI 64-bit variants, etc.

The covered register families mirror PCI/PCIe capability layout: standard config header fields, BARs, ROM base, capability pointer, interrupt fields, PCIe capability/device/link controls, MSI, MSI-X, vendor-specific enhanced capability, Advanced Error Reporting, TLP prefix logs, and ARI capability/control.

Dependencies are implicit: consumers need this header plus companion bitfield/mask headers or register access helpers elsewhere. This file supplies numeric offsets only; it does not define access semantics, masks, shifts, or synchronization.

Integration role is hardware ABI-sensitive. AMD DRM code can use these macros to address SR-IOV virtual function PCIe config registers through NBIO register access paths. The repeated `BASE_IDX 5` likely selects the register base table entry expected by the broader AMD register accessor layer.

Risks and study notes: treat the repetitive layout as intentional hardware data, not hand-authored logic. Edits are high risk because small offset or base-index mistakes can target the wrong VF or PCI capability. The chunk is partial and ends mid-definition, so the visible `VF15` block cannot be considered complete from this prompt alone.

### Chunk 5: `chunk-5ef75ac41b10-00005-of-00008`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`

This chunk is a generated-style AMDGPU NBIO 4.3.0 register offset header. It provides preprocessor constants mapping PCIe/NBIO configuration-space register names to numeric register offsets plus paired `_BASE_IDX` constants, consistently `5` in the visible region. It contains no functions or executable logic.

Important visible register groups:

- Tail of `DEV0_EPF0_VF15` PCIe capability offsets, including vendor-specific, AER, TLP prefix log, and ARI registers around `0x1bc40`-`0x1bccb`.
- `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`, base address comment `0x10141000`, with endpoint function 1 PCI config, MSI/MSI-X, AER, BAR, power budget, DPA, ACS, PASID, multicast, LTR, ARI, SR-IOV, and VF resize BAR offsets.
- `DEV0_EPF2` and `DEV0_EPF3` blocks at base comments `0x10142000` and `0x10143000`, following the same PCI/PCIe capability layout, but with fewer visible extended capabilities than EPF1.
- RCC port decode blocks at base comment `0x10131000`, including `regRCC_DEV0_1_*`, `regRCC_EP_DEV0_1_*`, `regRCC_DWN_DEV0_1_*`, and `regRCC_DWNP_DEV0_1_*` control/status/strap/link registers.
- MSI-X vector table offsets beginning at base comment `0x10170000`; each vector has four registers: `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL`. The visible sequence runs from vector 0 through the start of vector 173, with offsets increasing by 4 per vector.

Dependencies are implicit: consumers are C/C++ driver code and register access macros elsewhere in AMDGPU that likely combine `reg...` offsets with `_BASE_IDX` values to address MMIO/register spaces. This header depends only on the C preprocessor and naming conventions shared by adjacent AMD ASIC register headers.

Integration role: it is an ABI/hardware-description surface between AMDGPU driver code and NBIO hardware. The constants encode register layout for PCIe endpoint functions, virtual functions, RCC controls, and MSI-X table programming. Driver code can refer to symbolic names rather than hard-coded offsets.

Risks and caveats:

- Many symbolic names intentionally alias the same offset because multiple PCI config fields share one DWORD, e.g. `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, `DEVICE_CNTL`/`DEVICE_STATUS`, and ARI/PASID/ACS cap/control pairs. Callers need field masks/shifts from matching headers to avoid overwriting adjacent fields.
- The chunk begins mid-definition context and ends mid-line at `regPCIEMSIX_VECT173_ADDR_HI`, so file guards, includes, earlier address blocks, and later MSI-X vectors are not visible.
- Offsets appear regular and generated; manual edits would be high risk because a single wrong hex value could misprogram PCIe capabilities, interrupt vectors, or SR-IOV/VF resources.
- `_BASE_IDX` is uniformly `5` here; if consumer code assumes this across the full file, that assumption should be checked against unavailable portions before generalizing.

Study notes: read this file as a register map, not as implementation logic. The useful pattern is block identity plus offset progression: EPF blocks are separated by `0x400` in offset space (`0x10400`, `0x10800`, `0x10c00`), RCC registers cluster near `0xc440`, and MSI-X vectors are dense, four DWORDs per vector starting at `0x1c000`.

### Chunk 6: `chunk-5ef75ac41b10-00006-of-00008`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`

Partial generated-style register offset header for AMD NBIO 4.3.0. This chunk is entirely preprocessor constants: `reg...` offset macros plus matching `..._BASE_IDX` selectors. No functions, structs, includes, or executable logic are visible.

Important symbol groups visible:

- `regPCIEMSIX_VECT173_*` through `regPCIEMSIX_VECT255_*`: MSI-X table entries, each vector exposing `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL`, with contiguous offsets from roughly `0x1c2b4` through `0x1c3ff`; all use base index `5`.
- `regPCIEMSIX_PBA_0` through `regPCIEMSIX_PBA_7`: MSI-X pending bit array registers at `0x1c400`-`0x1c407`, also base index `5`.
- Shadow/config access blocks: `regSHADOW_*`, `regSUC_INDEX`, `regSUC_DATA`, `regSUM_INDEX`, `regSUM_DATA`, and `regSUM_INDEX_HI`.
- RCC strap registers: dense sets for device ports, BIF straps, and endpoint functions, including `regRCC_STRAP1_*`, `regRCC_DEV*_PORT_STRAP*`, and many `regRCC_DEV*_EPF*_STRAP*` names.
- BIF reset/control/status blocks: `regHARD_RST_CTRL`, `regSELF_SOFT_RST`, `regBIF_*_INTR_*`, FLR reset controls, D-state values, and D3HOT/D0 reset controls.
- BIF misc and error/credit/perf controls: `regBIFC_*`, `regNBIF_*`, `regSMN_MST_*`, PASID/error logging, power/clock controls, timeout detection, pool credit allocation, and high/low performance counter halves.
- RAS registers: `regBIFL_RAS_CENTRAL_*`, `regBIFL_RAS_LEAF*_CTRL/STATUS`, and IOHUB RAS signaling registers.
- PCIe/RCC/BIF decode blocks around base `0x10120000`: endpoint/downstream/device control registers, BIOS/driver/FW scratch registers, MMIO CAM remap registers, mailbox registers, GPU IOV controls, VF access enables/statuses, HDP flush/coherency controls, and doorbell aperture controls.
- GDC SION blocks use base index `3` instead of `5`, with offsets around `0x4f7400` and `0x4f7600`. These define DMA/HST client arbitration, burst target, timeslot, pool credit, SION control, and `S2A_DOORBELL_ENTRY_*_CTRL` registers.

Dependencies and integration role: this header is a low-level ABI/register map consumed by AMDGPU/NBIO code that needs symbolic register offsets. The paired `_BASE_IDX` macros are as important as the offsets because callers typically combine a register offset with a register-base table index when issuing MMIO/register access. The file’s comments identify hardware address blocks and base addresses, but the visible code itself only provides constants.

Risks and gotchas:

- The chunk starts and ends mid-file, so nearby guards, includes, earlier vector definitions, and later GDC definitions are unavailable.
- Many macros intentionally share the same offset, especially DPA/substate power allocation symbols such as several `regRCC_EP_DEV0_1_PCIE_F1_DPA_SUBSTATE_PWR_ALLOC_*` at `0x8d6a`/`0x8d6b` and several `regRCC_EP_DEV0_2_PCIE_F0_*` aliases around `0x8d70`-`0x8d72`. Treat duplicate offsets as hardware aliases unless confirmed otherwise.
- Numbering is sparse in strap blocks; missing strap numbers should not be filled in manually.
- Base index changes from `5` to `3` for GDC/SION registers, so copy-paste mistakes across address blocks would target the wrong register base.
- This appears generated or vendor-derived; manual edits risk desynchronizing register names, offsets, and base index metadata.

Study notes: read this file as a register namespace, not logic. The useful mental model is address block first, then register family, then per-function/per-vector repetition. For driver tracing, search for exact macro names such as `regBIF_BX_PF1_GPU_HDP_FLUSH_REQ`, `regBIF_BX1_BIF_DOORBELL_CNTL`, or `regPCIEMSIX_PBA_0` in consumer code to see how NBIO register accesses are formed.

### Chunk 7: `chunk-5ef75ac41b10-00007-of-00008`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`

This chunk is a generated-style AMD NBIO 4.3.0 register offset header. It contains only C preprocessor constants: MMIO register offsets named `reg...` plus PCI configuration-space offsets named `cfg...`. There are no functions, types, control flow, or runtime logic visible.

Purpose: provide symbolic offsets for AMDGPU/DRM code that programs NBIO, NBIF, GDC, PCIe, reset, RAS, SR-IOV, MSI/MSI-X, BAR, lane equalization, link-speed, and error-reporting registers.

Important visible register groups:

- `regGDC1_*`: GDC/NGDC controls, reserved registers, doorbell status, ATDMA/S2A misc control, early wakeup, and power-gating controls. These use `_BASE_IDX 3`.
- `regGDCSOC_*`: GDC RAS/error response block, including central status, leaf control/status registers, and misc controls. Address block comments show base address `0x1400000`.
- `regSHUB_*`: reset controls such as PF FLR reset, VPU reset, link reset, hard/soft reset, SDP port reset, and reset misc trailer.
- `regHST_CLK0_SW*_CL0_CNTL`: small syshub direct clock-control block.
- `cfgPSWUSCFG0_1_*`: PCIe upstream/config bridge-style config space, including standard PCI header fields, PM, PCIe capability, MSI, vendor-specific capabilities, AER, VC, ACS, MC, LTR, ARI, DLF, 16GT/32GT link capability, and margining registers.
- `cfgBIF_CFG_DEV0_RC1_*`: root-complex style PCI config offsets with slot capability/status, AER, lane equalization, ACS, DLF, 16GT/32GT support, and margining.
- `cfgBIF_CFG_DEV0_EPF0_1_*`: endpoint function 0 config offsets, including six BARs, MSI/MSI-X, AER, BAR enhanced capability, power budget, DPA, PASID, multicast, LTR, ARI, SR-IOV, VF resize BAR, and 32GT link registers.
- `cfgBIF_CFG_DEV0_EPF0_VF0_1` through `VF15_1`: repeated virtual-function config-space maps. These expose standard config header offsets, PCIe capability, MSI/MSI-X, vendor-specific capability, AER, and ARI, but not the full PF capability set.
- `cfgBIF_CFG_DEV0_EPF1_1`, `EPF2_1`, `EPF3_1`: additional endpoint functions. EPF1/EPF2 include richer capability maps; EPF3 is cut off mid-symbol in this chunk.

Dependencies and integration role: this header is meant to be included by AMDGPU ASIC-specific code and register access helpers. The `_BASE_IDX` macros likely select a register aperture/base table entry, while the numeric values are offsets passed to low-level MMIO or config-space read/write macros. The file depends on consumers knowing register width, access semantics, bit fields, and whether an offset is MMIO or PCI config space; none of that is defined in this chunk.

Risks and gotchas:

- Several symbols intentionally alias the same offset, especially MSI layouts, e.g. `MSI_MSG_ADDR_HI` and `MSI_MSG_DATA` at `0x00a8`, or `MSI_MASK_64` and `MSI_PENDING` at `0x00b0`. Consumers must choose the name matching the active MSI mode/layout.
- Config offsets are byte offsets, not all 32-bit register indices. Some lane and substate entries advance by one or two bytes.
- MMIO `reg...` entries and PCI config `cfg...` entries use different addressing domains; mixing them would be a serious hardware programming bug.
- This chunk starts and ends in the middle of the file, so include guards, generation metadata, preceding definitions, and the completed `EPF3` block are not visible.
- The repeated VF blocks are highly mechanical; edits should be generated or carefully diffed, not hand-maintained.

Study notes: treat this as ABI-like hardware interface data. The names encode block, device/function/VF identity, capability, and register role. For compiler or binary-tooling study, the key point is that these macros disappear after preprocessing and become immediate constants in register access code, so tracing actual hardware accesses requires following macro expansion in consuming C files.

### Chunk 8: `chunk-5ef75ac41b10-00008-of-00008`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_4_3_0_offset.h`

Partial view of an AMDGPU NBIO 4.3.0 ASIC register-offset header. This chunk defines preprocessor constants for PCIe configuration-space offsets under `cfgBIF_CFG_DEV0_EPF3_1_*`, apparently for device 0, endpoint/function path `EPF3_1`.

Important symbols are `#define` register names mapped to hexadecimal offsets, including PCIe power budgeting registers, Dynamic Power Allocation registers, ACS, PASID, and ARI capability/control registers. Examples include `PCIE_PWR_BUDGET_DATA_SELECT` at `0x0244`, `PCIE_DPA_CAP` at `0x0254`, `PCIE_ACS_CNTL` at `0x02a6`, `PCIE_PASID_CNTL` at `0x02d6`, and `PCIE_ARI_CNTL` at `0x032e`.

Dependencies are purely preprocessor-level: consumers include this header to access symbolic register offsets. The visible chunk has no functions, structs, includes, or runtime logic. Integration role is ABI/binary-tooling relevant because these constants encode hardware register layout; driver code using them depends on exact numeric values.

Risks are mostly correctness and generation drift. A wrong offset could make the driver read or write the wrong PCIe capability/control field. Several offsets are byte-granular and not all are 32-bit aligned, such as `0x025e`, `0x0261`, and `0x02a6`, so consumers must use access widths appropriate to the underlying register. The chunk begins mid-definition with a bare `0x0230`, indicating this is only the tail of a much larger generated-style header; nearby context is unavailable.

Study notes: treat these macros as data, not behavior. When tracing usage, search for the full macro prefix `cfgBIF_CFG_DEV0_EPF3_1_` and verify whether accessors expect byte offsets, dword offsets, or PCI config-space offsets. The final `#endif` closes a header guard or conditional region defined outside the visible chunk.
