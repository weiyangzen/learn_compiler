# Chunk Research: chunk_733a42effdf2_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_sh_mask.h`
Line range: 19558-21962

## Scope

This chunk is a middle slice of the generated AMD NBIO 2.3 shift/mask header. It defines preprocessor constants for register bit positions (`__SHIFT`) and bit masks (`_MASK`) across NBIF SDP voltage-change/reset controls, A2S/SDP bridge controls, RCC PFC PCIe function-control blocks, BIF reset and RAS blocks, SUM index/data accessors, and the first large portion of the `BIF_CFG_DEV0_EPF0` PCI/PCIe configuration space.

The range is data-only C preprocessor content. It contains no functions, structs, enums, inline helpers, or executable statements. The chunk starts mid-register with the final visible `NBIF_SDP_VWR_VCHG_DIS_CTRL` mask at line 19558, then covers complete adjacent register groups until it ends mid-register in `BIF_CFG_DEV0_EPF0_PCIE_DPA_CAP` at line 21962; the remaining `DPA_CAP` masks and following DPA registers are outside this requested range.

## APIs And Data Defined

- The public API surface is a set of generated `#define` constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- This line window contains 2,160 visible `#define` entries: 1,081 shift constants and 1,079 mask constants. The two-entry imbalance is due to the chunk start and end splitting register definitions across chunk boundaries.
- The opening SDP voltage-change group defines reset-override enables, reset-override values, and trigger bits for endpoint functions F0-F7 plus `SWDS_P0`, using low bits 0-7 and bit 24.
- The `BIFC_A2S_*` group exposes SDP disconnect hysteresis, read-response error mapping, WRR read/write weights, response reorder controls, tag FIFO behavior, VC tag allocations, class/attribute mapping, and completion-buffer reservations.
- Four repeated RCC PFC address blocks appear for `AMDGFX`, `AMDGFXAZ`, `USB`, and `PD_CONTROLLER`. Each has LTR latency/requirement fields, PME restore fields, sticky restored PCIe error status, saved TLP header/prefix log words, and auxiliary power override fields.
- The BIF reset block defines hard reset enables, self soft reset bits, driver/VPU reset bits, reset timing/mode controls, transaction-idle status for up to 31 VFs plus soft-PF, PF FLR control for PF0-PF7, interrupt status/mask bits for instance reset, PF FLR, D3hot-to-D0, power, PF D-state, and PF0 VF FLR events, explicit PF/VF FLR reset trigger registers, PF D-state target/ack values, D3hot-to-D0 reset controls, port D-state values, and USB SHUB reset behavior.
- The BIF RAS block defines central RAS interrupt/event disable controls, central and leaf status fields, per-leaf error injection and interrupt/event controls, per-leaf status for link-down and parity errors, IOHUB RAS interrupt control, and RAS viewer data from IOHUB.
- The SUM block defines full-width `SUM_INDEX` and `SUM_DATA` fields.
- The `BIF_CFG_DEV0_EPF0_*` block covers conventional PCI config fields, BARs, ROM base, capability pointers, adapter IDs, PMI capability/status, PCIe capability/device/link registers, MSI/MSI-X registers, vendor-specific enhanced capability registers, virtual channel capability/resource registers, device serial number registers, advanced error reporting status/mask/severity/log registers, BAR enhanced capability registers, power-budget enhanced capability registers, and the start of dynamic power allocation capability fields.

## Control Flow

There is no runtime control flow inside this chunk. The macros are compile-time constants consumed by register access helpers and field-update macros.

The typical consuming flow is:

1. NBIO-related C files include `nbio_2_3_offset.h` for register addresses and this `nbio_2_3_sh_mask.h` file for field layout.
2. Code reads or writes an MMIO/SMN register via helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `RREG32`, `WREG32`, or no-KIQ variants.
3. Field helpers such as `REG_SET_FIELD` and `WREG32_FIELD15` paste the register and field tokens into the matching `__SHIFT` and `_MASK` macros.
4. The computed value is written back to hardware, changing reset, interrupt, RAS, PCIe config, power-management, or virtualization behavior.

Because the macros are token-pasted by consumers, their names are part of the API. A field rename or suffix change can break compilation even if the numeric values are unchanged.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Consumers use these constants to manipulate hardware state in NBIO, including reset sequencing, PF/VF FLR handling, D-state transitions, PCIe error reporting, power-management capability state, MSI/MSI-X capability state, BAR sizing/control metadata, RAS interrupt/event routing, and PCIe virtual-channel/resource configuration.
- Many fields represent status bits rather than controls, especially FLR idle/status, interrupt status, RAS leaf/central status, PCI status, PCIe link/device status, and AER corrected/uncorrected error status.
- Several fields are control or policy bits whose writes can have immediate hardware effects: reset enable/trigger fields, interrupt masks, error masks/severity bits, PME enable/status restore fields, LTR requirement fields, D-state target fields, ECRC enable fields, VC arbitration fields, and power-budget/DPA capability fields.
- Full-width fields such as TLP header logs, TLP prefix logs, BAR base values, SUM data, and serial number dwords must be treated as whole-register data fields, not narrow bit flags.

## Dependencies

- Direct include users in this repository include `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v2_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/mxgpu_nv.c`, `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/navi10_ppt.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/sienna_cichlid_ppt.c`.
- The companion offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_offset.h`; it supplies the register addresses that pair with these field masks and shifts.
- The companion default header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_2_3_default.h`; consumers may compare or initialize register values against those defaults.
- Field manipulation depends on AMDGPU register macros and helpers defined outside this chunk, including `REG_SET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_FIELD15`, `RREG32_NO_KIQ`, `WREG32_NO_KIQ`, and `SOC15_REG_OFFSET`.
- Some similarly named NBIF headers, such as `nbif_6_3_1_offset.h` and `nbif_6_3_1_sh_mask.h`, expose related register maps for other IP versions. They are useful for comparison but are not substitutes for this NBIO 2.3 contract.

## Risks And Invariants

- Exact bit positions are the primary invariant. A wrong shift or mask can silently write the wrong hardware bit, which is especially risky for reset, FLR, interrupt masking, PCIe AER, RAS, and power-state fields.
- Shift and mask definitions must remain paired by register and field name. This chunk intentionally violates local pairing at the boundaries because line 19558 is only a trailing mask from the previous register and line 21962 ends before all `BIF_CFG_DEV0_EPF0_PCIE_DPA_CAP` masks are visible.
- Field widths vary from single bits to full 32-bit data words. Treating full-width logs, BARs, or SUM data as flag fields would corrupt diagnostics or configuration data.
- Several repeated register families use near-identical field layouts across PF0-PF7, VF0-VF30, RAS leaf0-leaf4, and PCIe BAR1-BAR6. Copy/paste or generated-name drift can compile cleanly while targeting the wrong function, VF, leaf, or BAR.
- Some mask names intentionally include repeated suffix words, for example fields under `*_ERR_MASK` produce macro names ending in `_MASK_MASK`. This is generated naming, not necessarily an error.
- Status, mask, and severity registers in AER use similar field sets with different semantics. Confusing status bits with mask or severity bits can hide errors, misclassify errors, or clear/log the wrong condition.
- Reset and FLR fields have sequencing implications. Consumers must honor surrounding hardware protocols and idle/status polling; this header only gives bit positions, not safe ordering rules.
- PCI/PCIe config-space fields include standard host-visible capability semantics. Incorrect masks can affect enumeration, BAR sizing, MSI/MSI-X setup, power management, or link capability reporting.

## Unresolved Cross-Chunk References

- The preceding chunk contains the beginning of `NBIF_SDP_VWR_VCHG_DIS_CTRL`; this chunk only includes its final `SWDS_P0_DIS_MASK`.
- The following chunk contains the rest of `BIF_CFG_DEV0_EPF0_PCIE_DPA_CAP` masks and subsequent DPA substate/control registers.
- Register offsets for every field in this chunk are outside this file and must be resolved through `nbio_2_3_offset.h`.
- Runtime ordering and hardware access policy are outside this chunk, mainly in NBIO, SR-IOV, SMU, reset, RAS, and PCIe configuration code.
- The generated source database for NBIO 2.3 is not present here, so the authoritative reason for reserved gaps, omitted bits, and repeated layouts must be inferred from neighboring generated headers or vendor register specifications.
