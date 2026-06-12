# Chunk Research: chunk_93d8fb20fafe_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 24412-26862

## Scope

This chunk is a generated-style AMD NBIO 2.3 register field mask header slice. It contains C preprocessor constants only: no functions, structs, enums, executable statements, or include guard boundaries are defined in this range.

The range defines 2,101 field macros: 1,048 `__SHIFT` constants and 1,053 `_MASK` constants. The macro API follows the AMD register-header convention where `REGISTER__FIELD__SHIFT` gives the low bit position and `REGISTER__FIELD_MASK` gives the packed bit mask. These masks are paired with address/config-offset constants from `nbio_2_3_offset.h`.

The chunk starts mid-register at `BIF_CFG_DEV0_EPF1_PCIE_PWR_BUDGET_DATA`, covers the remainder of the `DEV0_EPF1` PCIe capability and GPUIOV/VSEC area, then begins the `nbio_nbif0_bif_cfg_dev0_epf2_bifcfgdecp` address block and covers `DEV0_EPF2` PCI/PCIe config fields through `BIF_CFG_DEV0_EPF2_PCIE_DPA_STATUS`.

## APIs And Data Defined

The visible API is a large set of public macro names consumed through normal C inclusion. Major field groups include:

- `BIF_CFG_DEV0_EPF1_PCIE_PWR_BUDGET_*` tail fields: data scale, PM substate/state, type, power rail, and system allocated capability.
- `BIF_CFG_DEV0_EPF1_PCIE_DPA_*`: Dynamic Power Allocation extended capability list, capability, latency indicator, status, control, and substate power allocations 0-7.
- `BIF_CFG_DEV0_EPF1_PCIE_SECONDARY_*`, `LINK_CNTL3`, lane error status, and 16 lane equalization control registers for Gen3-style equalization presets and hints.
- `BIF_CFG_DEV0_EPF1_PCIE_ACS_*`, `ATS_*`, `PAGE_REQ_*`, `PASID_*`, `MC_*`, `LTR_*`, `ARI_*`, `SRIOV_*`, and `TPH_REQR_*` extended capability fields. These describe access control, address translation services, page request interface, process address space IDs, multicast, latency tolerance reporting, alternative routing-ID interpretation, SR-IOV controls/VF BARs, and TPH requester controls.
- `BIF_CFG_DEV0_EPF1_DATA_LINK_FEATURE_*` and `PCIE_PHY_16GT_*`: data link feature capability/status, 16 GT/s link cap/control/status, parity mismatch status, and 16 per-lane 16 GT/s equalization control fields.
- `BIF_CFG_DEV0_EPF1_PCIE_MARGINING_*`: margining capability/status and per-lane margining control/status fields for lanes 0-15.
- `BIF_CFG_DEV0_EPF1_PCIE_VF_RESIZE_BAR*`: VF resizable BAR extended capability and six VF BAR cap/control pairs.
- `BIF_CFG_DEV0_EPF1_PCIE_VENDOR_SPECIFIC_*_GPUIOV`: GPUIOV VSEC capability header, SR-IOV shadow, interrupt enable/status, reset control, HVVM mailbox words, context/FB accounting, region and P2P-over-XGMI controls, per-VF frame-buffer allocations for VF0-VF30, and scheduling data words for UVD, VCE, GFX, and UVD1 engines.
- `BIF_CFG_DEV0_EPF2_*` conventional PCI config fields: vendor/device ID, command, status, revision/class/header/BIST, BARs, subsystem IDs, ROM base, capability pointer, interrupts, vendor capability, power-management capability/status, SBRN/FLADJ/DBESL, PCIe capability, device/link capability/control/status, MSI and MSI-X, SATA capability/IDP, and vendor-specific capability fields.
- `BIF_CFG_DEV0_EPF2_PCIE_ADV_ERR_RPT_*`: AER extended capability list, uncorrectable error status/mask/severity, correctable error status/mask, AER capability/control, header logs, and TLP prefix logs.
- `BIF_CFG_DEV0_EPF2_PCIE_BAR*`, `PWR_BUDGET_*`, and the first `DPA_*` fields through DPA status.

Repeated register families are part of the API surface. Important repeated sets include EPF1 lanes 0-15, EPF1 margining lanes 0-15, EPF1 VF frame-buffer records VF0-VF30, EPF1 scheduler data words 0-8 for several engines, EPF2 BAR1-BAR6 cap/control pairs, AER log words 0-3, and DPA substate allocation slots.

## Control Flow

There is no runtime control flow in this chunk. The constants influence driver control flow indirectly when included code builds or decodes PCIe/NBIO register values.

Typical consuming flow:

1. A driver source includes `nbio_2_3_offset.h` for register or config-space addresses and `nbio_2_3_sh_mask.h` for field layout.
2. Register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_FIELD15`, or direct mask/shift expressions use these macro names through token pasting.
3. The composed values are written to PCI config or MMIO-backed NBIO registers, or read back to branch on hardware status.

The visible groups map to several conceptual flows outside this header: PCIe capability enumeration, link training/equalization and margining, SR-IOV VF enablement and BAR sizing, GPUIOV mailbox/interrupt/status handling, PCI power management, MSI/MSI-X setup, AER error reporting, power budgeting, and DPA state control.

## State And Data Effects

This chunk has no local mutable state and performs no reads or writes. Its constants describe stateful hardware fields:

- EPF1 capability fields describe a virtualized endpoint function with SR-IOV, PASID/ATS/PRI, ACS, ARI, LTR, TPH, DPA, resizable VF BAR, GPUIOV, mailbox, and per-engine scheduling state.
- EPF1 GPUIOV fields expose interrupt enables/status bits for GFX/UVD/UVD1/VCE command completion, hang recovery/FLR requests, VM-busy transitions, and HVVM mailbox events. HVVM mailbox DW1/DW2 pack per-VF transmit acknowledge and receive-valid bits for VF0-VF30 plus PF bits.
- EPF1 frame-buffer fields describe total FB available/consumed and per-VF FB size/offset pairs. P2P-over-XGMI fields separately expose VF and PF enable bits.
- EPF2 fields describe a second endpoint function's PCI config header and capability space, including command/status bits, link/device controls, MSI/MSI-X, SATA capability, AER logs, power budgeting, and DPA status.

Incorrect values here would not corrupt memory in the header itself, but would misprogram or misdecode hardware state in consumers.

## Dependencies

- Direct include consumers in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c`, each including both `nbio_2_3_offset.h` and this mask header.
- Display resource files include `nbio_2_3_offset.h` without the mask header in the checked include search, so this chunk is mainly relevant to NBIO, SMU, and virtualization-related code paths.
- The matching offset header uses config-space names with an inserted function instance, such as `cfgBIF_CFG_DEV0_EPF1_0_PCIE_DPA_CAP` and `cfgBIF_CFG_DEV0_EPF2_0_VENDOR_ID`, while this mask header omits that `_0` component in field macro names. Consumers must use the correct address macro family and field macro family together.
- Common AMDGPU register helpers rely on exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spellings. Renaming a field is an API break even if the numeric value is unchanged.
- Many similar values appear in other NBIO/NBIF generation headers, but this chunk is NBIO 2.3-specific generated hardware contract data.

## Risks And Invariants

- Numeric fidelity is the primary invariant. A one-bit shift or mask error can enable the wrong PCIe feature, clear the wrong error bit, alter VF memory exposure, or mis-handle mailbox status.
- Macro names are ABI-like within the source tree because token-pasting helpers derive names from register and field identifiers.
- Repeated lane, VF, BAR, log, and scheduler-word blocks must remain aligned with their instance suffixes. Copy/paste mistakes in generated blocks may compile cleanly while targeting the wrong VF, lane, or BAR.
- Some fields intentionally use full-width masks such as `0xFFFFFFFFL`; consumers must not assume every field is narrow or safe for partial updates without read-modify-write handling.
- EPF1 GPUIOV and EPF2 PCIe capability fields are security-sensitive in virtualized deployments: SR-IOV enablement, VF BAR size/base fields, P2P-over-XGMI, mailbox valid/ack bits, AER masks, ATS/PASID/PRI, and ACS controls affect isolation, peer access, and host/guest coordination.
- The file is generated-style data. Manual edits risk divergence from AMD's register database and from the companion offset/default headers.

## Unresolved Cross-Chunk References

- Lines 24404-24411 immediately before this chunk contain the `BIF_CFG_DEV0_EPF1_PCIE_PWR_BUDGET_DATA` heading plus its `BASE_POWER` mask and all shift definitions. This chunk starts with the remaining masks for that register.
- Lines after 26862 continue `BIF_CFG_DEV0_EPF2_PCIE_DPA_*` with DPA control and substate power allocation registers, followed by later EPF2 extended capabilities such as ACS/PASID outside this chunk.
- The full header's include guard, earlier NBIO register families, earlier EPF1 base PCI config fields, EPF0/other address blocks, later EPF2 groups, and closing `#endif` are outside this range.
- Absolute register/config offsets are not defined here. They live in `nbio_2_3_offset.h`, whose EPF1/EPF2 config names often include `_0` instance tokens absent from these field macros.
- Runtime semantics for mailbox ordering, SR-IOV enable sequences, AER handling, and link training live in driver source files and firmware/hardware contracts outside this chunk. A local search found includes of this header but no direct textual references to the specific EPF1 GPUIOV or EPF2 field names in this line range, so some fields may be consumed only indirectly, by generated tables, by firmware, or by out-of-tree code.
