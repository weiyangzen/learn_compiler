# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`
Chunk count: 6

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h/chunk-4a6a7569984c-00001-of-00006_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h/chunk-4a6a7569984c-00002-of-00006_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h/chunk-4a6a7569984c-00003-of-00006_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h/chunk-4a6a7569984c-00004-of-00006_research.md` |
| 5 | 1048576-1310720 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h/chunk-4a6a7569984c-00005-of-00006_research.md` |
| 6 | 1310720-1526528 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h/chunk-4a6a7569984c-00006-of-00006_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-4a6a7569984c-00001-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`

This chunk is a generated AMDGPU ASIC register-offset header for NBIO 2.3. It contains only preprocessor definitions: register/config-space symbolic names mapped to numeric offsets, plus companion `*_BASE_IDX` constants for MMIO-style registers. The file is protected by `_nbio_2_3_OFFSET_HEADER` and has no includes, functions, structs, or executable logic.

Important symbol families visible here:

- `mm*` registers for NBIO/BIF/RCC/GDC hardware blocks, grouped by `// addressBlock:` comments.
- `cfg*` PCI configuration-space offsets for bridge/root-port/device/function/VF views.
- `*_BASE_IDX` values select an address aperture/base index, commonly `0`, `1`, `2`, or `3`.
- PCIe capability/register ranges are heavily represented: MSI/MSI-X, AER, ACS, ATS, ARI, SR-IOV, PASID, TPH, DPA, LTR, L1 PM, 16GT PHY, lane equalization, margining, CCIX/ESM.
- GPU virtualization-related names appear in `GPUIOV`, `SRIOV`, `VF*`, `HVVM_MBOX`, scheduler DW registers, VF framebuffer entries, and mailbox/control offsets.
- Doorbell, HDP flush/coherency, BACO, reset, interrupt, LUT, ring-buffer, scratch, strap, and requester-id related registers are also defined.

Dependencies are implicit: consumers must include this header alongside corresponding mask/shift/value headers and AMDGPU register access helpers. This chunk alone gives numeric addresses but no bit fields, access permissions, reset values, ordering rules, or semantic descriptions.

Integration role: it is a low-level ABI/hardware contract layer used by AMDGPU NBIO/BIF code to avoid hard-coded register numbers. The distinction between `mm*` and `cfg*` names matters: `mm*` offsets are for MMIO/register-index access paths, while `cfg*` offsets model PCI config-space layouts.

Risks and gotchas:

- Several names intentionally share the same numeric offset, reflecting packed/overlaid hardware fields or alternative views, e.g. MSI data/mask variants and DPA substate allocations.
- Offsets are bare constants; using the wrong access path or `*_BASE_IDX` can silently target the wrong aperture.
- The chunk ends mid-definition at `cfgBIF_CFG_DEV0_EPF0_VF2_0_PCIE_HDR_LOG1`, so the VF2 block and file footer are incomplete in this view.
- Manual edits would be risky because these headers are usually generated from hardware register databases.
- Repeated PCI config layouts for EPF0/EPF1/EPF2/EPF3 and VF0/VF1/VF2 are similar but not identical; do not assume all functions expose the same capabilities.

Study notes: read this as a register map, not as logic. Start from the `addressBlock` comments to identify the hardware aperture, then use the exact symbol prefix to distinguish PF, VF, endpoint function, downstream/bridge, and switch/root-port views. For real behavior, pair these offsets with mask headers and the driver code that reads/writes them.

### Chunk 2: `chunk-4a6a7569984c-00002-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`

This chunk is a generated-style AMDGPU NBIO/NBIF register offset header. It contains C preprocessor `#define` constants mapping symbolic register/configuration names to numeric offsets for NBIO 2.3 PCIe/BIF virtual-function address blocks.

Purpose:
- Provides symbolic offsets for AMD NBIO PCIe configuration space and memory-mapped BIF/RCC registers.
- The visible portion focuses heavily on `DEV0_EPF0` SR-IOV virtual functions, especially PCI config-space definitions for `VF3` through `VF30`, then MMIO-style register offsets for `VF0` and start of `VF1`.

Important symbols/configuration:
- `cfgBIF_CFG_DEV0_EPF0_VF<n>_0_*`: PCI configuration-space offsets for virtual functions.
  - Standard PCI header fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision fields, BARs, ROM BAR, interrupt pins.
  - PCIe capability fields: `PCIE_CAP_LIST`, `DEVICE_CAP`, `DEVICE_CNTL`, `LINK_CAP`, `LINK_STATUS`, plus PCIe v2 fields.
  - MSI/MSI-X fields: `MSI_*`, `MSIX_*`.
  - Advanced error reporting fields: `PCIE_ADV_ERR_RPT_ENH_CAP_LIST`, `PCIE_UNCORR_ERR_*`, `PCIE_CORR_ERR_*`, `PCIE_HDR_LOG*`, `PCIE_TLP_PREFIX_LOG*`.
  - ATS/ARI extended capabilities: `PCIE_ATS_*`, `PCIE_ARI_*`.
- `mmBIF_BX_DEV0_EPF0_VF0_*`: BIF indexed MMIO access and VF control/status offsets.
- `mmRCC_DEV0_EPF0_VF0_*`: RCC registers for error logging, doorbell aperture enablement, config memory size, reserved config, and IOV function identification.
- `*_BASE_IDX` macros accompany MMIO register offsets and indicate register base index groups, visible values `0`, `2`, and `3`.
- MSI-X vector table entries for VF0 are exposed as `mmRCC_DEV0_EPF0_VF0_GFXMSIX_VECT{0..3}_{ADDR_LO,ADDR_HI,MSG_DATA,CONTROL}` plus `GFXMSIX_PBA`.

Dependencies:
- This file has no visible includes, functions, types, or executable logic in the chunk.
- Consumers are expected to be AMDGPU/NBIO driver code that includes this header and uses these macros with register access helpers.
- The symbolic naming encodes hardware block, device/function, VF number, and register name; correctness depends on matching the underlying ASIC register specification.

Integration role:
- Acts as a low-level hardware ABI between AMDGPU driver code and NBIO/NBIF hardware register layouts.
- The repeated VF register maps allow common driver paths to address equivalent PCIe config fields across many virtual functions by using the VF-specific symbol.
- MMIO `mm*` offsets and `BASE_IDX` values likely feed AMD register read/write helpers that combine an offset with a register-space base selector.

Risks:
- Offset errors are high impact: a wrong constant can read/write the wrong hardware register or PCI config field.
- Many MSI/MSI-X-related names alias offsets intentionally or structurally, e.g. `MSI_MSG_ADDR_HI` and `MSI_MSG_DATA` both at `0x00a8`; consumers must understand field layout and access width.
- The chunk begins mid-definition and ends mid-line, so file guards, generation metadata, earlier VF blocks, and the rest of VF1+ MMIO definitions are not visible here.
- Heavy repetition makes manual edits risky; this should be treated as generated or spec-derived data unless proven otherwise.

Study notes:
- Pattern is stable across `VF3` through `VF30`: the same PCI config register names repeat with identical offsets, only the VF number changes.
- Config-space offsets are byte offsets, while visible `mm*` register offsets appear as register indices paired with `BASE_IDX`.
- Useful landmarks: PCIe capability starts around `0x0064`, MSI at `0x00a0`, MSI-X at `0x00c0`, vendor-specific extended capability at `0x0100`, AER at `0x0150`, ATS at `0x02b0`, and ARI at `0x0328`.
- For analysis or refactoring, preserve exact macro names because downstream code may rely on generated naming conventions rather than abstractions.

### Chunk 3: `chunk-4a6a7569984c-00003-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`

This chunk is a generated-style AMD NBIO register offset header. It defines preprocessor constants for NBIF/RCC register offsets and their register-base index selectors for SR-IOV virtual functions under `DEV0_EPF0`, mainly `VF1` through a truncated start of `VF26`.

Important symbols follow a strict naming pattern:

- `mmBIF_BX_DEV0_EPF0_VF<N>_*`: BIF/NBIF register offsets for each virtual function.
- `mmRCC_DEV0_EPF0_VF<N>_*`: RCC register offsets for each virtual function.
- `*_BASE_IDX`: companion macro selecting the register aperture/base index.
- `MM_INDEX`, `MM_DATA`, `MM_INDEX_HI`: indirect MMIO access registers, consistently at offsets `0x0000`, `0x0001`, and `0x0006`, with base index `0`.
- `RCC_ERR_LOG`, `RCC_DOORBELL_APER_EN`, `RCC_CONFIG_MEMSIZE`, `RCC_CONFIG_RESERVED`, `RCC_IOV_FUNC_IDENTIFIER`: RCC per-VF configuration/status registers, mostly base index `2`.
- `BIF_BME_STATUS`, `BIF_ATOMIC_ERR_LOG`, doorbell GPA aperture registers, HDP coherency flush controls, GPU HDP flush request/done, transaction pending, address LUT bypass, mailbox buffers/control/interrupts: BIF per-VF control/status registers, base index `2`.
- `GFXMSIX_VECT{0..3}_{ADDR_LO,ADDR_HI,MSG_DATA,CONTROL}` and `GFXMSIX_PBA`: MSI-X vector table/PBA offsets, base index `3`.

Dependencies are purely C preprocessor based. This chunk contains no includes, functions, structs, or executable logic. Consumers are expected to include this header and use the `mm...` macros with AMDGPU register access helpers elsewhere. The values are hardware ABI: changing names, offsets, or base indices would affect driver access to NBIO/RCC registers.

Integration role: this file maps the NBIO 2.3 register address space for multiple SR-IOV virtual functions. The repeated VF blocks let shared driver code address equivalent registers for different VFs by selecting the matching macro set.

Risks and study notes:

- The chunk begins mid-definition and ends with a truncated macro value: `mmBIF_BX_DEV0_EPF0_VF26_GPU_HDP_FLUSH_DONE 0x010`, so this is not a complete view of the file.
- The file is highly repetitive; copy/paste or generator errors would be hard to spot manually.
- Register values are mostly identical across VFs, with only the `VF<N>` name changing. That consistency is useful for validation.
- `BASE_IDX` changes meaningfully by block: system MM registers use `0`, BIF/RCC PF/VF decode registers use `2`, and MSI-X decode registers use `3`.
- Since these constants are hardware-facing, review should prioritize exact offset/base-index correctness over style.

### Chunk 4: `chunk-4a6a7569984c-00004-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`

This chunk is a generated-style AMDGPU NBIO 2.3 register offset header. It defines preprocessor constants for NBIF/RCC PCIe and SR-IOV virtual-function register access, with both relative `mm*` register offsets and absolute `cfg*` configuration-space addresses.

Important visible symbol groups:

- `mmBIF_BX_DEV0_EPF0_VF{26..30}_*` and `mmRCC_DEV0_EPF0_VF{26..30}_*`: relative MMIO/register offsets plus matching `_BASE_IDX` constants.
- `cfgBIF_BX_DEV0_EPF0_VF{0..30}_*` and `cfgRCC_DEV0_EPF0_VF{0..30}_*`: absolute config addresses for per-VF blocks.
- `cfgPSWUSCFG0_1_*`: PCIe bridge/config-space definitions at base `0xfffe00000000`, including standard PCI config fields, PCIe capabilities, AER, ACS, LTR, ARI, L1 PM, DLF, PHY 16GT, margining, and CCIX-related registers.
- `cfgBIF_BX_PF0_*` and `cfgSUM_*`: PF and summary/index-data config access macros.
- `cfgBIF_CFG_DEV0_SWDS1_*`: another PCIe config decoder block beginning at `0xfffe10100000`; the chunk ends mid-definition at `cfgBIF_CFG_DEV0_SWDS1_DEVICE_CAP2`.

The repeated VF layout is the central pattern. Each VF has `MM_INDEX`, `MM_DATA`, and `MM_INDEX_HI`; RCC status/config registers such as `RCC_ERR_LOG`, `RCC_DOORBELL_APER_EN`, `RCC_CONFIG_MEMSIZE`, and `RCC_IOV_FUNC_IDENTIFIER`; BIF/HDP/doorbell/mailbox registers; and four MSI-X vector register groups plus `GFXMSIX_PBA`. The `cfg*` VF base addresses increase by `0x80000` per VF, while the visible MSI-X region is at VF base plus `0x42000`.

Dependencies are entirely macro-level: consumers include this header and use the constants with AMDGPU register access helpers elsewhere. The `_BASE_IDX` values visible here separate address spaces or register aperture bases: `0` for the MM index/data registers, `2` for many BIF/RCC PF/VF decode registers, and `3` for MSI-X-related RCC decode registers.

Integration role: this file is ABI/hardware-interface glue. It lets driver code refer to named ASIC registers instead of hard-coded numeric offsets, especially for SR-IOV VF management, mailbox communication, HDP coherency flushes, doorbell aperture setup, MSI-X programming, and PCIe capability/config access.

Risks and study notes:

- Treat values as hardware contract data; small numeric changes can break register access or corrupt unrelated device state.
- The chunk is partial: it begins after a truncated line and ends mid-macro, so include guards, provenance comments, and later definitions are not visible.
- The header is highly repetitive and likely generated from ASIC register databases; manual edits are risky unless mirrored from the source register spec.
- Note the apparent aliasing in `cfgPSWUSCFG0_1_MSI_MSG_ADDR_HI` and `cfgPSWUSCFG0_1_MSI_MSG_DATA`, both shown as `0xfffe000000a8`; this may reflect 32-bit vs 64-bit MSI layout naming, but should be verified against the register spec before use.

### Chunk 5: `chunk-4a6a7569984c-00005-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`

This chunk is a generated-style AMDGPU NBIO 2.3 register-offset header. It defines preprocessor constants mapping symbolic PCIe/NBIO configuration-space register names to absolute MMIO/config decode addresses. There is no executable logic here; the file’s value is ABI/hardware-interface stability for code that reads or writes GPU PCIe configuration, SR-IOV, virtual function, error reporting, and link-management registers.

Important visible symbol families include `cfgBIF_CFG_DEV0_SWDS1_*`, `cfgBIF_CFG_DEV0_EPF{0..3}_1_*`, and `cfgBIF_CFG_DEV0_EPF0_VF{0..12}_1_*`. Each address block is annotated with comments such as `addressBlock: nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp` and a `base address`, then exposes PCI-compatible fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, BARs, MSI/MSI-X, PCIe capability registers, AER registers, ACS/ATS/PASID/ARI/SR-IOV/TPH capabilities, link equalization, 16GT PHY, margining, and vendor-specific GPU I/O virtualization fields.

The EPF0/EPF1 physical-function blocks at `0xfffe10200000` and `0xfffe10201000` are broad: they include SR-IOV control and VF BAR resize registers, plus `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*` fields for mailbox, interrupt, reset, framebuffer allocation per VF, and scheduler-related DWORDs. EPF2/EPF3 differ visibly by including SATA-related fields (`SBRN`, `FLADJ`, `DBESL_DBESLD`, `SATA_CAP_*`, `SATA_IDP_*`) and long TPH steering-table arrays, but fewer GPU IOV fields in this chunk. The EPF0 VF blocks start at `0xfffe10300000` and repeat every `0x1000`, exposing a smaller virtual-function PCIe config surface.

Dependencies are purely C preprocessor based: consumers include this header and use these constants with AMDGPU register access helpers defined elsewhere. The constants encode byte offsets/addresses, including 8-bit, 16-bit, and 32-bit PCI config fields, so caller access width matters and is not represented by the macro type.

Integration role is low-level hardware description for the DRM AMD driver. It lets driver code address NBIO/BIF config decode registers by stable symbolic names instead of raw hex constants, especially for PCIe capability traversal, error handling, SR-IOV virtualization setup, and per-VF configuration.

Risks are mostly maintenance and correctness risks. Duplicate addresses are intentional for overlapping PCI layouts, for example `MSI_MSG_ADDR_HI` and `MSI_MSG_DATA` share an address in 32-bit/64-bit MSI variants, and `MSI_MASK_64` overlaps `MSI_PENDING`. Such aliases are easy to misuse without matching the active capability format. The chunk begins and ends mid-file, including a truncated final line, so include guards, generation metadata, and complete VF12+ coverage are not visible. Any manual edit to these values would be high risk because the naming pattern, base strides, and byte alignment must match silicon documentation exactly.

Study notes: treat this as register-map data, not behavior. When reading users of these macros, check access width, whether the target is PF vs VF, and whether the code is operating on EPF0/EPF1 GPU virtualization blocks or EPF2/EPF3 SATA/TPH-oriented blocks. For SR-IOV investigations, the key visible regions are EPF PF `PCIE_SRIOV_*`, `PCIE_VF_RESIZE_BAR*`, `PCIE_VENDOR_SPECIFIC_HDR_GPUIOV_*`, and the repeated `EPF0_VF<n>` config spaces.

### Chunk 6: `chunk-4a6a7569984c-00006-of-00006`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`

This chunk is the tail of an AMDGPU NBIO 2.3 register-offset header. It contains preprocessor constants mapping symbolic NBIF/BIF/PCIe configuration register names to absolute MMIO/config-space addresses. There is no executable logic here; its purpose is ABI-like hardware register naming for driver code that programs or reads NBIO, PCIe, SR-IOV, interrupt, doorbell, shadow, scratch, and related GPU interconnect registers.

Important visible symbol groups:

- `cfgBIF_CFG_DEV0_EPF0_VF13_1_*` through `cfgBIF_CFG_DEV0_EPF0_VF30_1_*`: repeated PCI configuration-space layouts for virtual functions VF13-VF30. Each VF block is based at a 0x1000 stride, e.g. VF13 `0xfffe1030d000`, VF14 `0xfffe1030e000`, through VF30 `0xfffe1031e000`.
- Each VF block defines common PCI header fields: `VENDOR_ID`, `DEVICE_ID`, `COMMAND`, `STATUS`, class/revision fields, BARs `BASE_ADDR_1` through `BASE_ADDR_6`, ROM/capability pointers, interrupt fields.
- Each VF block also defines PCIe capability registers: `PCIE_CAP_LIST`, `DEVICE_CAP`, `DEVICE_CNTL`, `LINK_CAP`, `LINK_CNTL`, `DEVICE_CAP2`, `LINK_CAP2`, MSI/MSI-X capability fields, vendor-specific enhanced capability fields, AER error reporting registers, ATS registers, and ARI registers.
- Several MSI aliases intentionally share addresses depending on 32-bit vs 64-bit MSI layout, for example `MSI_MSG_ADDR_HI` and `MSI_MSG_DATA` both map to offset `+0xa8`, while `MSI_MASK` and `MSI_MSG_DATA_64` both map to `+0xac`.
- `cfgSHADOW_*` constants under `nbio_nbif0_rcc_shadow_reg_shadowdec` map shadow PCI bridge/config registers at `0xfffe30000000`.
- `cfgBIF_BX_PF1_MM_INDEX`, `cfgBIF_BX_PF1_MM_DATA`, and `cfgBIF_BX_PF1_MM_INDEX_HI` expose PF indirect MMIO access registers at `0x30300000`.
- `cfgSYSHUB_*`, `cfgPCIE_INDEX*`, `cfgBIOS_SCRATCH_*`, `cfgSBIOS_SCRATCH_*`, and interrupt-control constants expose system hub, PCIe indexed access, BIOS scratch, and BIF interrupt registers.
- `cfgRCC_*`, `cfgEP_PCIE_*`, `cfgDN_PCIE_*`, and `cfgBIF_*` constants cover RCC straps/control, endpoint/downstream PCIe controls, reset, doorbell, BACO, address LUT, ring buffer, mailbox, GPUIOV, and transaction-pending state.
- `cfgA2S_*`, `cfgS2A_*`, `cfgNGDC_*`, and doorbell range constants cover GDC/A2S/S2A/NBIO glue and doorbell routing.
- Final `cfgRCC_DEV0_EPF0_GFXMSIX_VECT*` constants define MSI-X vector table entries and PBA at `0x30342000` and `0x30343000`.

Dependencies are purely preprocessor-level. Consumers must include this header and pair these offsets with the correct AMDGPU register access helpers and any corresponding mask/shift headers. This file depends on hardware documentation/code generation accuracy rather than C types or functions.

Integration role: this header is part of AMDGPU ASIC register metadata. Driver code can use these constants to address NBIO 2.3 registers without hard-coded numeric literals. The repeated VF register layout is especially relevant to SR-IOV/virtual-function configuration, PCIe capability handling, AER diagnostics, MSI/MSI-X programming, and GPU virtualization plumbing.

Risks and caveats:

- The constants are hardware-contract values; changing one value silently changes MMIO/config access behavior.
- Some symbolic names intentionally alias the same address because PCI capability layouts vary. Consumers must know whether they are handling 32-bit or 64-bit MSI forms.
- Address widths exceed 32 bits in the `0xfffe...` ranges, so consumers must not truncate these constants into 32-bit storage.
- The chunk begins mid-file and ends at `#endif`; include guards, license, earlier VF blocks, and related definitions are not visible here.
- Repetition makes manual edits error-prone. This appears generated; regeneration from the authoritative register source is safer than hand modification.

Study notes: read these constants as a register map, not behavior. The key pattern is a PCI config template repeated per VF with 0x1000 spacing, followed by shared NBIF/RCC/BIF/GDC control blocks in the `0x3030xxxx` and `0x3034xxxx` ranges. When tracing driver usage, search for exact macro names or register families like `cfgRCC_`, `cfgBIF_BX_PF_`, `cfgEP_PCIE_`, and `GFXMSIX` to find the code paths that perform actual reads/writes.
