# Chunk Research: chunk_c0875a664aa1_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h`
Line range: 1-2482

## Scope

This chunk is the opening slice of the generated AMD NBIO 6.1 register-offset header. It contains the AMD MIT-style license, opens the `_nbio_6_1_OFFSET_HEADER` include guard, and exports preprocessor constants for NBIO/PCIe configuration-space and MMIO register offsets.

The range is data-only. It defines no functions, structs, enums, inline helpers, runtime branches, or storage. Its public API is the set of `#define` symbols consumed by AMDGPU driver code and matching register default/shift-mask headers. The chunk contains 2,340 `#define` lines including the include guard and many `_BASE_IDX` companion macros.

## APIs And Register Surface

- Header guard: `_nbio_6_1_OFFSET_HEADER` is opened in this chunk and closes after the requested range.
- PCI configuration-space offset macros:
  - `cfgPSWUSCFG0_*` covers the upstream/root-port style bridge config block, including PCI identity, command/status, bridge windows, PMI, PCIe device/link capability registers, MSI, SSID/MSI-map, VC, AER, secondary PCIe, lane equalization, ACS, multicast, LTR, ARI, L1 PM substate, and ESM offsets.
  - `cfgBIF_CFG_DEV0_EPF0_0_*` and `cfgBIF_CFG_DEV0_EPF1_0_*` cover endpoint function 0 and function 1 config spaces. They include BARs, ROM BAR, MSI/MSI-X, PCIe capability groups, AER logs, resize-BAR-style capability offsets, power budget, DPA, ACS, ATS, PRI/page request, PASID, TPH requester, multicast, LTR, ARI, SR-IOV, and AMD GPUIOV vendor-specific mailbox/scheduling/framebuffer registers.
  - `cfgBIF_CFG_DEV0_SWDS0_*` covers the downstream/switch bridge config block, with bridge-window registers, slot controls, MSI, SSID, PCIe/VC/AER/secondary/lane/ACS offsets.
  - `cfgBIF_CFG_DEV0_EPF0_VF0_0_*` through `cfgBIF_CFG_DEV0_EPF0_VF15_0_*` repeat a compact virtual-function config-space layout for 16 VFs. Each VF block includes identity, BARs, PCIe capabilities, MSI/MSI-X, vendor-specific, AER, ATS, and ARI offsets.
- MMIO/indirect-access macros:
  - `mmMM_INDEX`, `mmMM_DATA`, and `mmMM_INDEX_HI` define the PF/VF system indirect register aperture.
  - `mmSYSHUB_INDEX_OVLP`, `mmSYSHUB_DATA_OVLP`, `mmPCIE_INDEX`, `mmPCIE_DATA`, `mmPCIE_INDEX2`, and `mmPCIE_DATA2` define system/PCIe indirect index-data windows.
  - `mmSBIOS_SCRATCH_*`, `mmBIOS_SCRATCH_*`, `mmBIF_RLC_INTR_CNTL`, `mmBIF_VCE_INTR_CNTL`, `mmBIF_UVD_INTR_CNTL`, and `mmGFX_MMIOREG_CAM_*` expose scratch, interrupt, and graphics MMIO remap/CAM control offsets.
  - `mmSYSHUB_INDEX` and `mmSYSHUB_DATA` define the syshub indirect pair in the `syshubdec` address block.
  - `mmRCC_*`, `mmEP_PCIE_*`, `mmDN_PCIE_*`, `mmPCIE_*`, and `mmBIF_*` define BIFDEC1/RCC/endpoint/downstream/BIF control offsets, including straps, PCIe control/status, DPA allocation aliases, reset, doorbell, bus-number, peer-FB offset, LTR, BACO, interrupt, and pending-transaction registers.
- `_BASE_IDX` macros pair with MMIO symbols and identify the SOC15-style register base index. In this chunk, base index `0` is used for system/syshub indirect windows, `1` for scratch/BIOS/GFX CAM registers in SYSDEC, and `2` for BIFDEC1/RCC/BIF registers.

## Control Flow

There is no runtime control flow. The only compile-time control is the include guard: once `_nbio_6_1_OFFSET_HEADER` is defined, repeated inclusion skips all definitions.

The implied consuming flow is:

1. ASIC-specific AMDGPU code includes this offset header, often with `nbio_6_1_sh_mask.h` and `nbio_6_1_default.h`.
2. Code passes `mm*` symbols and `_BASE_IDX` values into SOC15 register access helpers, or uses `cfg*` symbols as PCI configuration offsets.
3. Shift/mask headers define fields for the raw offsets, while this file supplies only the register locations.

## State Model

This chunk does not store or mutate state. It encodes hardware address/layout state as constants:

- `cfg*` values are byte offsets in PCI configuration space. Mixed 8-bit, 16-bit, and 32-bit register offsets are visible, for example identity bytes around `0x0000`, MSI aliases at `0x00a8`/`0x00ac`, DPA byte-sized substate allocation offsets, and enhanced capabilities above `0x0100`.
- Repeated config-space values across EPF0, EPF1, and VF0-VF15 are intentional because each function has its own config aperture with the same relative layout.
- Some different macro names intentionally share the same numeric offset because they represent alternative register interpretations. Examples include MSI 32-bit/64-bit aliases such as `*_MSI_MSG_ADDR_HI` and `*_MSI_MSG_DATA`, MSI mask/pending aliases, and several packed DPA substate allocation fields.
- `mm*` values are register offsets within named address blocks, with `_BASE_IDX` selecting the access aperture used by SOC15 helpers. The comments identify blocks such as `SYSPFVFDEC[0..767]`, `SYSDEC[0..767]`, `BIFDEC1[13440..14975]`, and `BIFPFVFDEC1[13440..14975]`.
- The chunk ends at `mmBIF_BACO_EXIT_TIME0 0x010c`; its companion base-index macro is on the next line outside the requested range.

## Dependencies

- Direct include users visible in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`, `mxgpu_ai.c`, `psp_v3_1.c`, `display/dc/resource/dce120/dce120_resource.c`, and PowerPlay include aggregators `vega10_inc.h` and `vega12_inc.h`.
- The file has no local `#include` directives and depends only on the C preprocessor.
- Correct use depends on sibling generated NBIO 6.1 headers:
  - `nbio_6_1_default.h` supplies reset/default values for many of these symbols.
  - `nbio_6_1_sh_mask.h` supplies field positions and masks.
- Runtime access depends on AMDGPU/SOC15 register helpers and PCI config access paths outside this header. This chunk alone cannot say whether a symbol is read through MMIO, indirect index/data, firmware table logic, or PCI config-space helpers.
- Similar symbols exist in other ASIC-version headers such as `nbio_2_3_offset.h`, `nbio_7_0_offset.h`, `nbio_7_4_offset.h`, and `nbif_6_1_offset.h`; consumers must include the header matching the selected IP version.

## Risks And Invariants

- The main invariant is generated register-map fidelity. Changing a numeric offset, macro name, or `_BASE_IDX` can silently redirect hardware programming to the wrong register.
- Repeated VF blocks are highly regular but should not be deduplicated manually; the generated symbol names are the compatibility contract for existing driver code and token-pasting helpers.
- Shared numeric offsets are not necessarily duplicate bugs. Many PCI capability layouts intentionally alias fields depending on MSI width, packed byte fields, or endpoint versus bridge interpretation.
- `cfg*` and `mm*` namespaces represent different access paths. A value that looks numerically valid in one namespace can be wrong if used with the other access mechanism.
- Virtualization-sensitive registers are prominent: SR-IOV, GPUIOV, ATS, PASID, PRI/page request, doorbell aperture, VF framebuffer allocation, HVVM mailbox, reset control, requester-ID restore, and peer-FB offset macros affect isolation, enumeration, and reset behavior.
- Power/link-management registers such as DPA allocation, LTR, L1 PM substate, lane equalization, clock request, BACO, and PCIe speed/control offsets are sequencing-sensitive in consumers, but sequencing rules are not represented here.
- The chunk boundary splits a register/base-index pair at `mmBIF_BACO_EXIT_TIME0`, so any mechanical completeness check over this chunk alone will see that symbol without its `_BASE_IDX` companion.

## Unresolved Cross-Chunk References

- The include guard closing `#endif` is outside this chunk.
- `mmBIF_BACO_EXIT_TIME0_BASE_IDX` starts at line 2483, just after the requested range. Later lines continue the `nbio_nbif_bif_bx_pf_BIFDEC1` block with more BACO timers, memory/power status, HDP flush, GPUIOV, mailbox, LUT, pad, and related BIF control offsets.
- This range provides offsets only. Field meanings require the NBIO 6.1 shift/mask header, and reset values require the NBIO 6.1 default header.
- The chunk shows generated address-block comments but not the SOC15 base-address tables that turn `_BASE_IDX` plus offset into an absolute MMIO address.
- Consumer-side control flow is outside the chunk, so this report cannot determine which of the many generated offsets are actively used on Vega10/Vega12 paths versus retained as generated reference data.
