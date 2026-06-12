# Chunk Research: chunk_2c323bb9a397_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_sh_mask.h`
Line range: 17769-20133

## Scope

This chunk is a data-only slice of the generated NBIF 6.3.1 shift/mask header. It contains C preprocessor constants for register bitfield positions (`__SHIFT`) and bit masks (`_MASK`) used by AMD GPU NBIF/NBIO code. There are no functions, structs, enums, inline helpers, or executable statements in this range.

The range starts inside the existing `RCC_STRAP1_RCC_BIF_STRAP0` register definition, continues through strap, reset, interrupt, D-state, power-gating, DMA/SDP/SMN, performance, atomic-error, and PASID-error register fields, and ends inside the `BIF_PASID_ERR_CLR` register definition. The chunk includes 2,178 `#define` lines.

## APIs And Data Defined

The public API surface is the generated macro namespace:

- `REGISTER__FIELD__SHIFT` constants give the least-significant bit position for a field.
- `REGISTER__FIELD_MASK` constants give the raw bit mask for the same field.
- Consumers typically pair these macros with register offset macros from `nbif_6_3_1_offset.h` and field helpers such as `REG_GET_FIELD`, `REG_SET_FIELD`, or `WREG32_FIELD15_PREREG`.

Major visible register groups include:

- `RCC_STRAP1_RCC_BIF_STRAP0` through `RCC_STRAP1_RCC_BIF_STRAP6`: BIF strap controls for PCIe generation disable/kill bits, expansion ROM/VGA/BIOS pins, SWUS aperture configuration, error-ignore behavior, DLF/PHY margining, vlink timing, power-break behavior, production mode, partition capability bits, and related reserved fields.
- `RCC_STRAP1_RCC_DEV0_EPF0_STRAP*`, `RCC_STRAP1_RCC_DEV0_EPF1_STRAP*`, and `RCC_DEV0_EPF2/3/4/5/6_STRAP*`: endpoint/function strap fields for device IDs, subsystem IDs, revision IDs, function class codes, MSI/MSI-X, PASID, ATS/PRI, atomics, slot/power-management capability, poisoned advisory reporting, auxiliary power, and similar PCIe capability exposure for PF/function variants.
- `nbif_bif_rst_bif_rst_regblk`: reset-control fields in `HARD_RST_CTRL`, `RSMU_SOFT_RST_CTRL`, `SELF_SOFT_RST`, `BIF_GFX_DRV_VPU_RST`, `BIF_RST_MISC_CTRL*`, per-PF FLR reset controls, interrupt status/mask registers, D-state values, D3Hot-to-D0 reset controls, and USB/SHUB reset coupling.
- `nbif_bif_misc_bif_misc_regblk`: miscellaneous NBIF controls including ROM/strap BIOS control, scratch and interrupt-line registers, outstanding VC allocation, BIFC miscellaneous controls, BME error logging, LC timers, DMA attribute overrides, SDP disconnect controls, PASID checking, ATHUB activity behavior, performance counters, register-interface error policy, power-gating controls, SMN master endpoint behavior, self-ring settings, strap write control, pending checks, GMI weighted-round-robin weights, power-break request, atomic error logs, DMA MP4 errors, and PASID error log/clear fields.

## Control Flow

There is no runtime control flow in this chunk. The macros influence runtime behavior only when included by C code that reads, writes, or updates NBIF registers.

The typical consuming flow is:

1. A NBIF/NBIO implementation includes `nbif_6_3_1_offset.h` and this matching `nbif_6_3_1_sh_mask.h`.
2. Code selects a register offset macro such as `regBIFC_MISC_CTRL0`, `regHARD_RST_CTRL`, or `regBIF_PASID_ERR_LOG`.
3. Field helper macros paste the register and field names into this header's `SHIFT` and `MASK` constants.
4. The helper masks and shifts caller-provided values, performs MMIO read/modify/write operations, or extracts field values from MMIO reads.

Because the constants are compile-time data, a bad bit position or mask does not change C control flow directly. It redirects the bit-level effect of later hardware accesses, which can change reset sequencing, PCIe capability reporting, power-state transitions, error logging, interrupt masking, PASID handling, or performance counter behavior.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. It defines the bit layout used by later code to interpret and modify hardware state.

Hardware state affected by consumers includes:

- Strap-derived configuration for NBIF, PCIe endpoint functions, SR-IOV/GPUIOV, PASID/ATS/PRI, MSI/MSI-X, ROM/VGA exposure, and generation/link behavior.
- Reset and recovery state for hard reset, RSMU soft reset, self soft reset, FLR, D3Hot-to-D0 reset, link reset, and per-PF reset interrupt status/masks.
- D-state and power-management state for device functions, port D-state acknowledgement, NBIF power gating, idleness counters, and power-break status/request handling.
- Error status/logging state for BME-low conditions, unsupported/poisoned/atomic transaction cases, DMA MP4 errors, PASID errors, SMN error-response data forcing, and register-interface error policy.
- Interconnect and request handling state for DMA attributes, SDP disconnect hysteresis, GSI/GMI/HRP behavior, outstanding virtual-channel allocation, GMI WRR weights, self-ring settings, and MMIO/DMA performance counters.

Several fields are clear-on-write or clear-control style by name, especially `CLEAR_*` fields in BME and atomic error logs and `BIF_PASID_ERR_CLR`. Consumers must treat these as side-effecting hardware controls rather than ordinary persistent configuration bits.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbif_v6_3_1.c` directly includes this header with the matching offset header and uses the generated macros through SOC15 register-access helpers.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbif/nbif_6_3_1_offset.h` supplies the corresponding `reg*` register offsets and `*_BASE_IDX` values. For this chunk's visible registers, many matching offsets are in the `RCC_STRAP1`, `nbif_bif_rst`, and `nbif_bif_misc` regions of that file.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c` includes the NBIF 6.3.1 offset header; any use of field-level NBIF macros from display code would need this shift/mask header or an equivalent include path.
- The macros depend on AMD register helper conventions from the amdgpu codebase, especially token-pasting helpers that expect exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` spellings.
- Field semantics depend on the ASIC register database that generated this file. The source database is not present in the chunk, so this report infers behavior from names and surrounding generated structure.

## Risks And Invariants

- Numeric fidelity is the central invariant. A one-bit shift or mask error can silently program the wrong hardware field while preserving compilation.
- Macro names are part of the API. Renaming, changing suffix order, or normalizing inconsistent-looking names can break token-pasting users.
- Some field names contain `MASK` as part of the hardware field name, producing macros such as `*_MASK__SHIFT` and `*_MASK_MASK`. These are intentional generated names and should not be simplified by string-based cleanup tools.
- Repeated per-function blocks must remain aligned. PF/function-specific groups for DEV0 F0-F6 often have the same bit layout with only the function suffix changed; copy/paste or regeneration drift can target the wrong function.
- Some comment-only register headings appear with no fields in this chunk, for example several strap placeholders. Tools that infer register completeness from comments alone may overcount usable APIs.
- Clear bits and log/status bits should not be treated like ordinary writable configuration. Misusing `CLEAR_*`, PASID clear, FLR status/mask, or atomic-error log fields can hide diagnostic state or acknowledge hardware conditions prematurely.
- This is not a standalone semantic unit: it starts after earlier `RCC_STRAP1_RCC_BIF_STRAP0` field definitions and ends before the full `BIF_PASID_ERR_CLR` field list.

## Unresolved Cross-Chunk References

- Lines before 17769 contain the start of `RCC_STRAP1_RCC_BIF_STRAP0`, including its comment heading and early shift definitions. This chunk only sees the last four shift fields and the mask list for that register.
- Lines after 20133 contain the remaining `BIF_PASID_ERR_CLR` fields and subsequent NBIF register definitions, so the clear-register API is incomplete in this requested range.
- The matching offsets and base indexes for these registers are in `nbif_6_3_1_offset.h`, outside this source chunk. Absolute MMIO addresses cannot be derived from this chunk alone.
- Actual read/write call sites, synchronization requirements, and hardware sequencing rules are outside this header, primarily in NBIF/NBIO implementation files and shared amdgpu SOC15 register helpers.
- The generated register database is not visible, so reserved fields, gaps, repeated layouts, and ASIC-specific strap meanings cannot be independently validated from this chunk alone.
