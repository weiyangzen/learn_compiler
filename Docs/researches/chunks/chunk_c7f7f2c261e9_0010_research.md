# Chunk Research: chunk_c7f7f2c261e9_0010

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`  
Line range: 22156-24581

## Scope

This chunk is part of a generated AMD NBIO 6.1 register shift/mask header. It contains C preprocessor constants only: no functions, structs, runtime branches, or storage definitions are introduced here. The visible lines define field bit positions (`__SHIFT`) and masks (`_MASK`) for NBIF/BIFC/SMN control registers, RCC PFC registers, BIF reset/RAS registers, and a large portion of PCIe configuration-space fields for `BIF_CFG_DEV0_EPF0_1`.

The chunk begins in the middle of the `BIFC_PERF_CNTL_1` register definition and ends in the middle of `BIF_CFG_DEV0_EPF0_1_PCIE_SRIOV_INITIAL_VFS`; neighboring chunks are required for complete boundary registers.

## APIs and Definitions

The exported "API" is the generated macro namespace consumed by AMDGPU register helpers:

- `<REGISTER>__<FIELD>__SHIFT` gives a field's starting bit.
- `<REGISTER>__<FIELD>_MASK` gives the field mask in the register value.
- Comment lines such as `//DEV0_PF0_FLR_RST_CTRL` identify the current hardware register.
- `// addressBlock: ...` comments delimit generated hardware address blocks but do not define symbols.

Within this line range there are 2,147 `#define` lines: 1,073 shift constants and 1,074 mask constants. The count mismatch is caused by chunk boundaries: the start omits earlier `BIFC_PERF_CNTL_1` shift fields, and the end includes the `SRIOV_INITIAL_VFS` shift but not its matching mask.

Main register groups visible in this chunk:

- Residual NBIF/BIFC/SMN controls:
  - `BIFC_PERF_CNTL_1` completion and 32-bit MMIO/DMA performance counter value registers.
  - `NBIF_REGIF_ERRSET_CTRL`, SMN endpoint zero-byte write/read enables for PF0-PF7, SMN error-response data behavior, self-ring interrupt/vector controls, and `BIF_GMI_WRR_WEIGHT`.
- `nbio_nbif_rcc_pfc_amdgfx_RCCPFCDEC` and `nbio_nbif_rcc_pfc_amdgfxaz_RCCPFCDEC`:
  - Parallel `RCC_PFC_AMDGFX*` and `RCC_PFC_AMDGFXAZ*` definitions for PCIe LTR snoop/non-snoop latency fields, PME restore enable/status, sticky restore of PCIe error status/TLP header logs, and auxiliary power overrides.
- `nbio_nbif_bif_rst_bif_rst_regblk`:
  - Hard and soft reset controls (`HARD_RST_CTRL`, `RSMU_SOFT_RST_CTRL`, `SELF_SOFT_RST`, `BIF_GFX_DRV_VPU_RST`) for NBIF, SMN, interrupt, DMA, host, GMI, XGMI, audio, ACP, HDA, and related sub-blocks.
  - Reset miscellaneous controls, FLR idle status for GFX VFs, per-PF FLR reset controls for PF0-PF7, interrupt status/mask registers for instance reset, PF FLR, D3hot-to-D0, power, PF D-state, and PF0 VF FLR events.
  - PF FLR reset request registers, PF/VF D-state value registers, per-PF D3hot/D0 reset controls, and port D-state value.
- `nbio_nbif_bif_ras_bif_ras_regblk`:
  - `BIF_RAS_LEAF0_CTRL`, `LEAF1_CTRL`, and `LEAF2_CTRL` poison/parity detection, error-event, stall, local/remote error, and interrupt-vector fields.
  - Miscellaneous BIF RAS controls, IOHUB RAS interrupt control, and IOHUB virtual wire routing.
- `nbio_nbif_bif_cfg_dev0_epf0_bifcfgdecp`:
  - Standard PCI config fields for endpoint function `DEV0_EPF0_1`: vendor/device IDs, command/status, revision/class/header/BIST, BARs, adapter ID, ROM BAR, capability pointer, interrupt line/pin, min grant, max latency.
  - PCI power management capability and status/control fields, PCIe capability, device/link capabilities, controls, and status including PCIe capability 2/link 2/slot 2 fields.
  - MSI and MSI-X capability fields, vendor-specific enhanced capability, virtual-channel capabilities/resources, device serial number, AER uncorrectable/correctable status/mask/severity/header logs/TLP prefix logs.
  - Resizable BAR capability/control fields for BAR1-BAR6, power-budgeting, Dynamic Power Allocation, secondary PCIe capability, link control 3, lane error status, and per-lane equalization control for lanes 0-15.
  - ACS, ATS, Page Request Interface, PASID, TPH requester, multicast, LTR, ARI, and the beginning of SR-IOV enhanced capability/control/status fields.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior occurs only in C code that includes this header and uses the constants with register access helpers such as `REG_SET_FIELD`, `RREG32_*`, and `WREG32_*`.

The encoded layouts support runtime flows such as:

- Programming NBIO performance counters and SMN/BIF routing policies.
- Enabling, masking, polling, and clearing PF/VF FLR, D-state, power, and reset interrupts.
- Handling BIF RAS poison/parity reporting and IOHUB interrupt routing.
- Reading and writing PCIe configuration-space capability fields for power management, PCIe link/device control, MSI/MSI-X, AER, ACS/ATS/PRI/PASID, ARI, and SR-IOV.

This header does not validate values, sequence register writes, or enforce PCIe/RAS/reset ordering.

## State and Data Model

The macros describe mutable memory-mapped hardware state, but do not store state themselves. State represented by this chunk includes:

- NBIF/BIFC counter enable/reset/select fields and 32-bit counter values.
- SMN endpoint policy bits for PF0-PF7 and SMN error-response handling.
- RCC PFC LTR and PME/sticky error restore state for the AMDGFX and AMDGFXAZ PFC decode blocks.
- Reset topology state across hard reset, RSMU soft reset, self soft reset, function-level reset, D-state transitions, and per-PF/per-VF reset interrupt status/masks.
- BIF RAS detection/reporting/stall state for poison and parity errors, plus IOHUB RAS interrupt routing.
- PCIe endpoint configuration and capability state for PF0, including BAR layout, power management, link/device capabilities, interrupt capabilities, AER logs, lane equalization, ACS/ATS/PRI/PASID, multicast, LTR, ARI, and partial SR-IOV capability state.

Most masks are 16-bit or 32-bit constants with an `L` suffix. Several PCIe config fields are packed low/high within a 32-bit word, while many capability registers expose full-width payload/log fields with `0xFFFFFFFFL` masks.

## Dependencies and Consumers

This header is paired with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h`, which provides the matching register offsets. The macros are included directly by:

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`
- `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`
- Vega powerplay include aggregators such as `vega10_inc.h` and `vega12_inc.h`

Visible consumers use this generated namespace through AMDGPU register helper macros:

- `nbio_v6_1.c` programs NBIO/PCIe behavior with `RREG32_PCIE`, `WREG32_PCIE`, `RREG32_SOC15`, `WREG32_SOC15`, and `REG_SET_FIELD`. The file includes this header and the matching offset header, although the specific fields in this chunk are mostly generated surface rather than heavily direct-referenced there.
- `mxgpu_ai.c` includes this header for SR-IOV/MxGPU mailbox and interrupt register access. Its FLR and mailbox flows are related to the PF/VF virtualization and reset state represented by this chunk, even where the exact visible fields are in adjacent parts of the same generated header.
- Other ASIC generations have parallel `nbif_6_1`, `nbif_6_3_1`, `nbio_7_0`, and `nbio_2_3` shift/mask headers with similar register names, so consumers must include the NBIO 6.1-specific header for this ASIC's exact bit layout.

## Risks and Edge Cases

- Generated-header drift is high impact. A wrong shift or mask compiles cleanly but can corrupt hardware register programming, especially for reset, RAS, PCIe capability, or SR-IOV fields.
- The chunk boundaries split register definitions. `BIFC_PERF_CNTL_1` is incomplete at the start, and `BIF_CFG_DEV0_EPF0_1_PCIE_SRIOV_INITIAL_VFS` is incomplete at the end.
- Reset and FLR fields are stateful and timing-sensitive. This header exposes masks for reset enables, masks, status, and triggers, but the safe ordering lives in runtime reset and virtualization code.
- RAS fields include detection, event-generation, stall, and status bits. Confusing enable/status masks can suppress error reporting or leave error conditions uncleared.
- PCIe capability fields are standardized but hardware-specific in placement within this generated config decode block. Using the wrong generation's header can misprogram capabilities such as ACS, ATS, PASID, PRI, ARI, or SR-IOV.
- Many repeated per-PF and per-lane definitions are visually similar. Single-field generation errors or copy/paste mistakes are hard to detect by inspection and can affect only one PF, VF group, or PCIe lane.

## Unresolved Cross-Chunk References

- Previous chunk: needed for the start of `BIFC_PERF_CNTL_1`, including the missing enable shift definitions and the comment/register context before line 22156.
- Previous chunks: needed for earlier NBIO 6.1 register groups, including the offset/mask context that precedes the residual BIFC and SMN definitions in this chunk.
- Next chunk: needed for the rest of `BIF_CFG_DEV0_EPF0_1_PCIE_SRIOV_INITIAL_VFS` and the remaining SR-IOV fields such as total/number of VFs, VF stride/device ID, supported/system page size, VF BARs, migration-state array, and following GPU IOV vendor-specific capabilities.
- Matching `nbio_6_1_offset.h`: required to pair these field layouts with actual register addresses and base indices.
- Runtime reset, RAS, PCIe, and SR-IOV code: required to determine which of the many generated masks are actively used on each supported ASIC and which are generated but dormant.
