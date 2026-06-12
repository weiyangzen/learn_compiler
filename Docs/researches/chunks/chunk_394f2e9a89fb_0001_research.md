# Chunk Research: chunk_394f2e9a89fb_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_offset.h`
Line range: 1-2440

## Scope

This chunk is the opening slice of the generated AMD NBIO 7.4 register-offset header. It starts with the AMD MIT-style license, opens the `_nbio_7_4_OFFSET_HEADER` include guard, and defines PCI/PCIe configuration-space offsets for NBIO/NBIF address blocks.

The content is data-only preprocessor API: register-name macros mapped to numeric offsets. There are no C functions, structs, enums, inline helpers, executable statements, or runtime control flow. The visible range contains 2,338 `#define` lines including the include-guard macro.

The visible address blocks are:

- `nbio_pcie0_pswuscfg0_cfgdecp`, a bridge/root-port-style `cfgPSWUSCFG0_*` block at lines 26-233.
- `nbio_nbif0_bif_cfg_dev0_epf0_bifcfgdecp`, a full endpoint function 0 block at lines 236-587.
- `nbio_nbif0_bif_cfg_dev0_epf1_bifcfgdecp`, a full endpoint function 1 block at lines 590-941.
- `nbio_nbif0_bif_cfg_dev0_swds_bifcfgdecp`, a downstream/switch-style `cfgBIF_CFG_DEV0_SWDS0_*` block at lines 944-1117.
- `nbio_nbif0_bif_cfg_dev0_epf0_vf0_bifcfgdecp` through `nbio_nbif0_bif_cfg_dev0_epf0_vf15_bifcfgdecp`, virtual-function configuration blocks at lines 1120-2440.

## APIs And Data Defined

The API surface is a flat namespace of C preprocessor constants. Each macro maps an ASIC register/configuration field name to a byte offset within the named address block. All visible blocks state `base address: 0x0`; consumers must combine these offsets with the correct address-space selection, base index, or indirect access path outside this header.

The `cfgPSWUSCFG0_*` block models a PCIe bridge/root-port configuration space. It includes standard PCI config IDs and status/control offsets, bridge window registers, PM capability, PCIe device/link capabilities, MSI, SSID/MSI map, vendor-specific and VC enhanced capabilities, device serial number, AER status/mask/severity/header logs, secondary PCIe capability, ACS, multicast, LTR/ARI, L1 PM substate, ESM, data link feature, 16 GT/s PHY/equalization, and lane margining offsets.

The `cfgBIF_CFG_DEV0_EPF0_0_*` and `cfgBIF_CFG_DEV0_EPF1_0_*` blocks model physical endpoint function configuration spaces. They include standard PCI endpoint headers, BAR1-BAR6, ROM BAR, interrupt pins, PM and PCIe capabilities, MSI/MSI-X tables, vendor/VC/AER capabilities, resizable BAR controls, power budget, DPA, secondary PCIe, ACS, ATS, page request, PASID, multicast, LTR/ARI, SR-IOV capability and VF BAR controls, TPH requester, data link feature, 16 GT/s/equalization, lane margining, VF resizable BAR controls, and a GPU IOV vendor-specific region.

The GPU IOV vendor-specific region appears for both EPF0 and EPF1. It defines offsets for SR-IOV shadowing, interrupt enable/status, reset control, HVVM mailbox dwords, context/total framebuffer/offsets, P2P over XGMI enable, per-VF framebuffer registers for VF0 through VF30, and scheduler allocation blocks for UVD, VCE, GFX, and UVD1.

The `cfgBIF_CFG_DEV0_SWDS0_*` block is bridge/downstream-port-shaped rather than full endpoint-shaped. It includes bridge bus/window registers, bridge IRQ control, PM/PCIe link and slot capabilities, MSI, SSID, vendor-specific/VC/AER/secondary/ACS capabilities, data link feature, 16 GT/s PHY/equalization, and lane margining. It does not expose the endpoint-only SR-IOV/PASID/PRI/TPH/GPU IOV blocks visible in EPF0/EPF1.

The `cfgBIF_CFG_DEV0_EPF0_VF<n>_0_*` blocks for VF0 through VF15 repeat a compact virtual-function configuration layout. Each VF block includes standard PCI endpoint identification/header/BAR offsets, adapter/ROM/cap pointer/interrupt offsets, PCIe device/link capability and status offsets, MSI/MSI-X offsets, vendor-specific capability offsets, AER status/mask/severity/header/TLP prefix logs, ATS offsets, and ARI offsets.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time flow is the include guard opened at line 21 and defined at line 22. The closing guard for the first guarded section is outside this chunk.

Runtime behavior is indirect. Driver code includes this header, then passes these offset macros into AMDGPU register access helpers such as `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, `RREG32`, `WREG32`, and field helpers paired with `nbio_7_4_sh_mask.h`. The macros determine which NBIO/NBIF hardware configuration-space location those consumers read or write.

Typical consuming flow:

1. NBIO, PSP, or SMU code includes `nbio/nbio_7_4_offset.h`, often with `nbio/nbio_7_4_sh_mask.h`.
2. A register access helper combines an ASIC block id, instance, base index, and one of these offset macros.
3. Driver code reads, writes, or patches the selected register/configuration location.
4. Hardware state changes or status is decoded according to the corresponding NBIO register layout.

## State And Data Effects

This chunk has no mutable C state and performs no reads or writes itself. Its constants describe hardware-visible configuration state that consumers may manipulate.

Consumer-visible state includes PCI IDs, command/status bits, BAR and ROM aperture registers, interrupt/MSI/MSI-X configuration, PM state, PCIe device/link/link2/link3 controls and status, slot controls, AER error status/masks/severity and logs, ACS/ATS/PASID/PRI/ARI/SR-IOV capability controls, LTR and L1 PM substate controls, ESM controls, DLF/16 GT/s/equalization/lane margining controls, and GPU IOV mailbox/framebuffer/scheduler partitioning registers.

Several offsets intentionally alias because PCI capabilities reinterpret the same location depending on configuration mode. Examples visible in this chunk include MSI address/data layouts where `MSI_MSG_ADDR_HI` and `MSI_MSG_DATA` can both be `0x00a8`, and 32-bit versus 64-bit MSI mask/pending/data layouts sharing `0x00ac` or `0x00b0`. These aliases are part of the hardware ABI and should not be treated as duplicate-definition bugs.

Many VF blocks share identical offsets with only the VF number embedded in the macro name. The macro name identifies the target function/register contract; the numeric offset alone is not sufficient to identify which PF/VF config aperture is being addressed.

## Dependencies

This header has no `#include` dependencies in the visible range. It depends only on C preprocessor support for object-like macros.

Visible repository consumers include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v7_4.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/psp_v11_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/psp_v12_0.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/arcturus_ppt.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/aldebaran_ppt.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu13/smu_v13_0_6_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega20_inc.h`.

The paired field-layout header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_7_4_sh_mask.h`. The offset macros in this file provide register locations; the shift/mask header provides field encodings for use with `REG_SET_FIELD`, `REG_GET_FIELD`, and related AMDGPU helpers.

Related NBIF/NBIO generated headers for other generations have similar macro names and layouts, but they are not interchangeable. Some nearby headers use different naming without the `_0` suffix or contain extra fields such as extended MSI data, so cross-generation substitution is unsafe without ASIC validation.

## Risks And Invariants

Exact generated-register-map fidelity is the main invariant. These offsets encode a hardware ABI; changing one numeric value can make driver code read or write the wrong PCIe/NBIO configuration register.

Macro spelling is also ABI-like inside the driver tree. Consumers and generated field helpers rely on precise names, and some names include function, VF number, or `_0` instance suffixes even when offsets repeat.

Offset aliases are expected in PCI config-space capability layouts. Deduplicating aliases mechanically can break 32-bit versus 64-bit MSI interpretations or capability-specific naming used by consumers.

The blocks are highly repetitive, especially EPF0/EPF1 and VF0-VF15. Copy/paste or generator drift is hard to detect by compilation alone because a wrong offset remains a valid integer macro.

Security and virtualization-sensitive registers are exposed as ordinary constants. SR-IOV, VF BARs, GPU IOV mailbox/context/framebuffer partitioning, ATS, PASID, PRI, ARI, ACS, interrupt masking, and P2P-over-XGMI controls affect isolation and device assignment behavior when programmed by higher-level code.

The visible include guard is not closed inside the requested range. This slice alone is not a standalone compilable header even though it ends at a clean block boundary.

## Unresolved Cross-Chunk References

Lines after 2440 continue the same source file with additional NBIO/NBIF offset blocks, beginning with `nbio_nbif0_bif_bx_pf_SYSPFVFDEC` at line 2448. Those later sections are outside this report.

The first visible include-guard `#endif` is outside this chunk. Later file structure appears to contain additional generated sections after that guard, so whole-file guard behavior must be analyzed in a later chunk or merged report.

The corresponding bitfield masks and shifts are not in this file; they must be resolved through `nbio_7_4_sh_mask.h`.

Absolute MMIO/SMN addressing, base-index selection, indirect config-space access mechanics, and PF/VF aperture selection are not encoded in this chunk. They are supplied by SOC15/NBIO access helpers, SMN headers, and consuming driver code.

Hardware reset values, legal programming sequences, side effects, and capability enablement policy are not documented here. The header states offsets only; safe sequencing for PCIe link control, SR-IOV, ATS/PASID/PRI, AER, and GPU IOV setup must be inferred from consumers and hardware documentation.
