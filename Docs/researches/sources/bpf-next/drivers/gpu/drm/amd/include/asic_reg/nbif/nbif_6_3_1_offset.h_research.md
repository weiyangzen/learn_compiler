# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h`
Chunk count: 5

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h/chunk-69b119f589a8-00001-of-00005_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h/chunk-69b119f589a8-00002-of-00005_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h/chunk-69b119f589a8-00003-of-00005_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h/chunk-69b119f589a8-00004-of-00005_research.md` |
| 5 | 1048576-1168667 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h/chunk-69b119f589a8-00005-of-00005_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-69b119f589a8-00001-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h`

This chunk is a generated-style AMD GPU NBIF 6.3.1 register offset header. It contains only preprocessor constants: PCI/PCIe configuration-space byte offsets (`cfg...`) and MMIO register indices plus register-base selector metadata (`reg...` and `*_BASE_IDX`). There is no executable logic, type definition, function, or inline helper in the visible portion.

Important symbols are organized by commented `addressBlock` groups. The first set defines raw PCI config offsets for root complex and endpoint functions, including `cfgIRQ_BRIDGE_CNTL`, `cfgBIF_CFG_DEV0_EPF0_*`, `cfgBIF_CFG_DEV0_EPF1_*`, and virtual function blocks `cfgBIF_CFG_DEV0_EPF0_VF0_*` through at least `VF7_*`. These cover standard PCI header fields, BARs, MSI/MSI-X, PCIe capability registers, AER logs, SR-IOV, ACS, PASID, ARI, LTR, DPA, link equalization, 16GT/32GT link registers, lane margining, and VF resize BAR capabilities.

The second visible family defines indirect/MMIO register names such as `regBIF_BX0_PCIE_INDEX`, `regBIF_BX0_BIOS_SCRATCH_*`, `regBIF_BX0_DRIVER_SCRATCH_*`, `regBIF_BX0_FW_SCRATCH_*`, `regRCC_DEV0_0_*`, `regRCC_DEV0_EPF0_*`, `regGDC0_*`, and `regGDC_S2A0_*`. Each register has a companion `*_BASE_IDX` constant, apparently selecting one of several register aperture/base-address spaces. The visible base indices include `0`, `1`, `2`, `3`, and `5`.

The header depends only on the C preprocessor and include guards (`_nbif_6_3_1_OFFSET_HEADER`). It does not include other headers in this chunk. Consumers are expected to include this file alongside matching mask/shift headers or driver access macros that know how to interpret `reg...` offsets and `*_BASE_IDX`.

Integration-wise, this file is ABI/binary-tooling relevant because these constants encode hardware register layout. The same PCI config fields appear in both byte-offset form (`cfg...`, e.g. `0x0064`) and register-index form (`reg...`, e.g. `0x10019`) after base-address comments such as `0x10140000`. Driver code can use these symbols to program PCIe, SR-IOV, doorbell, mailbox, scratch, BACO, HDP flush, and GPU virtualization-related NBIF/RCC/GDC registers without hard-coded numeric literals.

Risks are mostly maintenance and correctness risks. Many names intentionally alias the same address because subfields share a 32-bit register word, such as `MSI_MSG_ADDR_HI` and `MSI_MSG_DATA`, or `SRIOV_CONTROL` and `SRIOV_STATUS`. Some DPA substate allocation symbols also collapse onto the same register index in the `reg...` form. Consumers must use the correct mask/shift definitions elsewhere; using only these offsets can accidentally overwrite neighboring fields. The file is also large and repetitive, so manual edits would be error-prone and should likely come from the upstream register generation source.

Study notes: distinguish `cfg...` byte offsets from `reg...` dword-like register indices. Pay attention to the `addressBlock` comment before a symbol because identical offset values recur across PF, VF, EPF0, and EPF1 blocks. The chunk ends mid-definition at `regBIF_CFG_DEV0_EPF0_VF0_MSI_PENDING_BASE_IDX`, so this is only a partial view of the full header.

### Chunk 2: `chunk-69b119f589a8-00002-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h`

This chunk is a generated-style AMD NBIF 6.3.1 register offset header. It defines preprocessor constants for PCIe/NBIF configuration-space register offsets and their register-base index values. The visible chunk is data-only: no functions, types, includes, or conditional compilation appear here.

Important symbol groups:

- `regBIF_CFG_DEV0_EPF0_VF1_*` through `regBIF_CFG_DEV0_EPF0_VF7_*`: virtual-function PCI config registers for endpoint function 0. Each VF block repeats the same layout: vendor/device IDs, command/status, class fields, BARs, interrupt fields, PCIe capability, MSI/MSI-X, AER logs, vendor-specific capability, TLP prefix logs, and ARI capability/control.
- The VF register offsets advance by `0x400` per VF in the header values: VF1 starts at `0x18400`, VF2 at `0x18800`, VF3 at `0x18c00`, continuing through VF7 at `0x19c00`. Comments show corresponding MMIO base addresses advancing by `0x1000`.
- `regBIF_CFG_DEV0_EPF1_*`, `regBIF_CFG_DEV0_EPF2_*`, `regBIF_CFG_DEV0_EPF3_*`: endpoint physical-function config blocks. These include standard PCI/PCIe config fields plus extended capabilities such as AER, BAR enhancement, power budget, DPA, ACS, PASID, ARI, and for EPF1 also SR-IOV and VF resize BAR registers.
- `regRCC_DEV0_1_*`, `regRCC_EP_DEV0_1_*`, `regRCC_DWN_DEV0_1_*`, `regRCC_DWNP_DEV0_1_*`: RCC/PCIe port decode control registers, including bus/link controls, requester ID restore, LTR, scratch/control/status, strap registers, error control, RX/TX controls, and link-speed controls.
- `regRCC_PFC_AMDGFX_*` and `regRCC_PFC_AMDGFXAZ_*`: PFC restore/control registers for AMDGFX and AMDGFXAZ blocks, including LTR, PME restore, sticky restore slots, and auxiliary power control.
- `regPCIEMSIX_VECTN_*`: MSI-X table entries. Each visible vector has `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL` at a stride of four offsets. The visible range starts at vector 0 offset `0x1e000` and reaches vector 32, where the chunk truncates mid-definition.

All visible `_BASE_IDX` constants are `5`, so consumers likely pair these offsets with a common NBIF register aperture/base selector. Several logical fields intentionally share the same offset, e.g. `VENDOR_ID`/`DEVICE_ID`, `COMMAND`/`STATUS`, `DEVICE_CNTL`/`DEVICE_STATUS`, MSI data/mask variants, and ARI cap/control. Correct use depends on companion mask/shift definitions from other headers, not visible here.

Dependencies are implicit rather than lexical: this file is meant to be included by AMDGPU/NBIF register-access code or generated register definition layers. It supplies numeric register names, but it does not define access helpers, bitfields, register width, locking, endianness, or hardware sequencing.

Risks and study notes:

- Treat this as ABI/hardware contract data. Manual edits to offsets or names can silently redirect MMIO/config-space accesses.
- Shared offsets are not duplicates to deduplicate blindly; they represent multiple fields in the same DWORD.
- The chunk begins and ends mid-file, so VF0 context before this chunk and the remainder of the MSI-X table after vector 32 are not visible.
- The repetitive layout makes stride mistakes easy to spot: VF and EPF blocks use regular offset spacing, while capability-specific regions contain sparse jumps such as AER at `*54`, BAR enhancement at `*80`, PASID at `*b4`, ARI at `*ca`, SR-IOV at `*cc`, and VF resize BAR at `0x10530` for EPF1.

### Chunk 3: `chunk-69b119f589a8-00003-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h`

Partial view of an AMDGPU NBIF 6.3.1 register-offset header. This chunk is entirely preprocessor constants: register symbolic names mapped to numeric offsets plus matching `_BASE_IDX` constants, all visible `_BASE_IDX` values being `5`. It is hardware-description source rather than executable logic.

Purpose: provide compile-time register addresses for NBIF/PCIe-related blocks used by AMD GPU driver code and generated register-access macros. The largest visible section defines MSI-X table entries `regPCIEMSIX_VECT33_*` through `regPCIEMSIX_VECT255_*`, with each vector exposing `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, and `CONTROL`. Offsets are contiguous: each vector consumes four registers, ending at `regPCIEMSIX_VECT255_CONTROL 0x1e3ff`.

Important visible register groups:
- `PCIEMSIX_VECT*`: MSI-X vector table address/data/control offsets.
- `RCC_PFC_USB_*` and `RCC_PFC_PD_CONTROLLER_*`: PFC/LTR/PME/sticky restore/aux power control blocks for USB and PD controller address blocks.
- `PCIEMSIX_PBA_0..7`: MSI-X pending bit array registers.
- `SHADOW_*`, `SUC_INDEX`, `SUC_DATA`: shadow/SUC indexed access registers.
- `SUM_INDEX`, `SUM_DATA`, `SUM_INDEX_HI`: SUM indexed access registers.
- `RCC_*_STRAP*`: strap registers for devices, ports, BIF, and endpoint functions.
- `BIF_RST_*`, `*_FLR_RST_*`, `*_D3HOTD0_*`, `*_DSTATE_VALUE`: reset, FLR, D-state, and interrupt status/mask controls.
- `BIFC_*`, `MISC_SCRATCH`, interrupt line controls, DMA attribute overrides, PASID/status/perf-related misc registers.

Dependencies are implicit: consumers need AMDGPU register access infrastructure that interprets these offsets and base indices. This header itself has no includes or functions in the visible chunk, so dependency direction is outward: C driver code includes it to name hardware registers without hard-coded literals.

Integration role: this is ABI/binary-tooling-relevant because register offsets must match the ASIC hardware specification exactly. Driver code likely combines symbols like `regPCIEMSIX_VECT64_CONTROL` with generated shift/mask headers or MMIO helpers to program interrupts, reset behavior, power-management state, and PCIe function straps.

Risks:
- Off-by-one or sequence errors in generated MSI-X offsets would program the wrong interrupt vector.
- Changing `_BASE_IDX` values would redirect access to a different register aperture/base.
- Strap/reset register names are sparse in places, so consumers must not assume every numbered strap exists.
- This chunk starts mid-file, with a dangling `ROL_BASE_IDX 5`, so surrounding context may contain the beginning of an interrupted macro name.

Study notes: treat this as generated hardware metadata. Validate patterns mechanically when editing: MSI-X vector `N` starts at `0x1e000 + 4*N` for the visible range, with `ADDR_LO`, `ADDR_HI`, `MSG_DATA`, `CONTROL` in order. For non-contiguous strap/reset groups, trust explicit symbols over arithmetic reconstruction.

### Chunk 4: `chunk-69b119f589a8-00004-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h`

This chunk is a generated-style AMDGPU ASIC register offset header for NBIF 6.3.1. It contains only preprocessor constants mapping symbolic register names to MMIO/register offsets plus companion `_BASE_IDX` selector values. The visible portion spans NBIF/BIF/RCC/GDC/SION/RAS/reset/doorbell/VF/MSI-X related register blocks.

Important symbols are `reg...` macros such as `regBIFC_PERF_CNTL_1`, `regNBIF_PGMST_CTRL`, `regRCC_EP_DEV0_2_EP_PCIE_CNTL`, `regBIF_BX1_PCIE_INDEX`, `regBIF_BX_PF1_MAILBOX_CONTROL`, `regGDC_DMA_SION_CL*_...`, and per-VF symbols like `regBIF_BX_DEV0_EPF0_VF0_*` through the start of VF12. Each register has a matching `*_BASE_IDX`; visible values include `5` for many NBIF/RCC/BIF blocks at base `0x10100000` or `0x10120000`, `3` for GDC/SION and MSI-X-like blocks, `2` for VF BIF/RCC PF/VF windows, and `0` for VF `MM_INDEX/MM_DATA/MM_INDEX_HI`.

The file is organized by comments naming `addressBlock` and `base address`, for example `nbif_bif_ras_bif_ras_regblk`, `nbif_rcc_ep_dev0_BIFDEC1`, `nbif_bif_bx_SYSDEC`, `nbif_gdc_dma_sion_SIONDEC`, and repeated `nbif_bif_bx_dev0_epf0_vfN_*` blocks. These comments are the main configuration metadata visible in the chunk and help consumers understand which decode/window a macro belongs to.

Dependencies are implicit: this header is meant to be included by AMDGPU driver code that performs register reads/writes through AMD register-access helpers. The chunk itself has no functions, types, includes, guards, or bitfield definitions visible. It likely pairs with separate mask/shift headers or driver code that supplies access macros, but those are not present in the prompt and should not be assumed here.

Integration role is ABI/hardware-facing: these constants are the stable symbolic bridge between driver logic and ASIC register addresses. Code elsewhere can avoid hard-coded numeric offsets by using names like `regBIF_BX1_BIF_DOORBELL_CNTL` or `regRCC_DEV0_EPF0_VF0_GFXMSIX_VECT0_ADDR_LO`.

Risks/study notes: several distinct names intentionally share the same offset, especially DPA substate allocation fields around `0x8d6b` to `0x8d73`; consumers must rely on the correct associated bitfields elsewhere. VF blocks are highly repetitive and use identical offsets per VF, so errors can arise from copying the wrong VF-numbered macro. `_BASE_IDX` values vary by block and are part of address resolution, not decorative metadata. This chunk begins and ends mid-file, so header guards, earlier register blocks, later VF12 continuation, and any trailing definitions are unavailable here.

### Chunk 5: `chunk-69b119f589a8-00005-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h`

This chunk is the tail of an AMDGPU NBIF 6.3.1 register-offset header. It defines preprocessor constants for per-virtual-function NBIF/BIF/RCC register offsets, mostly for `DEV0_EPF0_VF12` through `VF23`, ending with the file’s closing `#endif`.

Important symbols are all `#define` register-offset macros plus paired `_BASE_IDX` macros. Visible groups repeat per VF:
- `regBIF_BX_DEV0_EPF0_VF*_MM_INDEX`, `MM_DATA`, `MM_INDEX_HI` for indexed MMIO access under `SYSPFVFDEC`, with base index `0`.
- `regBIF_BX_DEV0_EPF0_VF*_BIF_BME_STATUS`, `BIF_ATOMIC_ERR_LOG`, doorbell aperture registers, HDP coherency flush/invalidate controls, GPU HDP flush request/done, transaction pending, and mailbox registers under `BIFPFVFDEC1`, usually base index `2`.
- `regRCC_DEV0_EPF0_VF*_RCC_ERR_LOG`, `RCC_DOORBELL_APER_EN`, `RCC_CONFIG_MEMSIZE`, `RCC_CONFIG_RESERVED`, and `RCC_IOV_FUNC_IDENTIFIER`, also base index `2`.
- `regRCC_DEV0_EPF0_VF*_GFXMSIX_VECT{0..3}_{ADDR_LO,ADDR_HI,MSG_DATA,CONTROL}` and `GFXMSIX_PBA` under `BIFDEC2`, base index `3`.

Dependencies are implicit C preprocessor consumers in AMDGPU driver code; this header itself contains no functions, types, includes, or executable logic in the visible chunk. It depends on external register-access macros/helpers knowing how to combine a register offset with `_BASE_IDX`.

Integration role: it is ABI/binary-tooling-relevant hardware description data. Driver code can use these constants to address SR-IOV virtual-function NBIF/RCC registers without hard-coded numeric literals. The repeated VF layout indicates hardware register windows are structurally identical across VFs, with small omissions visible for later VFs: `VF16` and onward in this chunk omit the `HDP_MEM_COHERENCY_FLUSH_ONLY_CNTL` and `HDP_MEM_COHERENCY_INVALIDATE_ONLY_CNTL` macros that are present for `VF13`-`VF15`.

Risks: mistakes in these constants can cause reads/writes to target the wrong hardware register, which is especially sensitive for doorbells, MSI-X vectors, mailboxes, and coherency flush controls. Because this is generated-style repetitive data, copy/paste or generation drift is a practical risk. Consumers must also use the matching `_BASE_IDX`; the same numeric offset can mean different physical address spaces depending on the base index.

Study notes: read this as a register map, not application logic. The naming encodes block, device/function, VF number, and register purpose. The visible pattern is useful for comparing VF register coverage and spotting missing or intentionally absent registers across VFs, but this chunk alone should not be used to conclude the full file’s scope or generation source.
