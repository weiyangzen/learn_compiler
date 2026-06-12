# Chunk Research: chunk_941ab6397473_0033

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 78914-81270

## Scope

This chunk is a middle slice of the generated NBIO 6.1 shift/mask header. It defines C preprocessor constants for 16-bit bitfields in the `DWC_E12MP_PHY_X4_NS_X4_1` PCIe/PHY register namespace. The range is data-only: it contains no functions, structs, enums, inline helpers, or executable statements.

The slice starts inside the `DWC_E12MP_PHY_X4_NS_X4_1_SUPX_DIG_ANA_MPLLA_OVRD_OUT` register definition, after that register's early `__SHIFT` macros and at the first visible `MPLLA_CAL_MASK`. It then covers the rest of supervisor/common PHY fields, lane-X digital/analog fields, and ends at the `RAWCMNX_DIG_MEM_CMN2_B0_R8__DATA_MASK` definition. The next `RAWCMNX_DIG_MEM_CMN2_B0_R9` register is outside this requested range.

## APIs And Data Defined

- The public API surface is a generated set of `#define` constants named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- The constants describe field bit positions and masks for 16-bit register values. Mask values in this chunk are consistently `0x....L`; many reserved fields cover the unused high bits.
- The requested range contains 2,133 `#define` directives: 1,061 visible `__SHIFT` definitions and 1,072 visible `_MASK` definitions. The count is intentionally unbalanced because the chunk begins in the middle of `MPLLA_OVRD_OUT` after several shift definitions from the prior chunk.
- Most names are under `DWC_E12MP_PHY_X4_NS_X4_1_SUPX_*` for supervisor/common PHY registers, `DWC_E12MP_PHY_X4_NS_X4_1_LANEX_*` for a lane template, and `DWC_E12MP_PHY_X4_NS_X4_1_RAWCMNX_*` for raw common memory-window words.

Major visible register families include:

- Supervisor digital/analog PLL and RTUNE controls: MPLLA/MPLLB override outputs, RTUNE override/output/status fields, RX termination override, MPLL power-control calibration, PLL override/status, stabilization and power timing thresholds, coarse tune values, skip-calibration tune values, and spread-spectrum phase/frequency registers.
- Supervisor analog measurement and override controls: MPLLA/MPLLB misc, override, ATB, RTUNE, switch power/misc measurement, bandgap, and digital RTUNE set/stat values for RX/TX up/down paths.
- Lane-X ASIC override and direct ASIC interfaces: lane loopback, TX override inputs and outputs, RX override inputs and outputs, RX EQ override fields, direct TX/RX ASIC input/output fields, RX CDR/VCO ASIC inputs, equalizer controls, pstate fields, LBERT control, and RX/TX detect/ack/status fields.
- TX and RX power-control and calibration state: TX pstate P0/P0S/P1/P2 enable/reset/data fields, TX power-up timers, RX pstate P0/P0S/P1/P2 enable/reset/clock/CDR/deserializer fields, RX power-up timers, VCO calibration controls, VCO calibration timing, and VCO status outputs.
- RX alignment, CDR, DPLL, adaptation, and statistics: XAUI comma mask, RX LBERT count/sync, CDR phase/frequency detector and spread-spectrum controls, DPLL frequency bounds, adaptation configuration and reset controls, ATT/VGA/CTLE/DFE status fields, DFE/slicer offset fields, pattern match controls, sample/stat counters, and statistic control fields.
- Lane digital-to-analog override outputs and analog lane controls: TX analog override, TX termination code override, TX equalization override, RX control/power/VCO override, RX calibration DAC/control/select fields, AFE/CTLE/scope/slicer/IQ controls, analog status, TX/RX ATB and power override registers, CDR/AFE measurement fields, RX calibration muxes, RX termination/slicer/vreg controls.
- Raw common memory window words: `RAWCMNX_DIG_MEM_CMN2_B0_R0` through `R8`, each exposing a full-width `DATA` field at shift `0x0` with mask `0xFFFFL`.

## Control Flow

There is no runtime control flow in this chunk. It is a generated bitfield contract consumed through macro expansion by AMDGPU/NBIO code and related power-management or display resource code.

The typical consuming flow is:

1. A C file includes `nbio_6_1_offset.h` and `nbio_6_1_sh_mask.h`.
2. The register offset macro selects an MMIO/SMN register address, while the matching `__SHIFT` and `_MASK` macros isolate or build a field value.
3. Register helper macros or direct bit operations use `(value & FIELD_MASK) >> FIELD__SHIFT` for reads, or `(field << FIELD__SHIFT) & FIELD_MASK` for writes.
4. The resulting register value programs PHY PLLs, lane TX/RX behavior, calibration, equalization, status collection, or debug/measurement paths.

This chunk therefore affects control flow indirectly. A wrong mask or shift can make later code program a different bitfield while still compiling cleanly.

## State And Data Effects

- The chunk has no mutable state and performs no reads or writes by itself.
- Its constants are compile-time data used to interpret and construct hardware register values.
- Hardware state reached by consumers includes MPLLA/MPLLB enable/reset/calibration/output controls, RTUNE and RX termination calibration, lane TX/RX reset/data/rate/pstate/width controls, TX EQ and termination settings, RX AFE/CTLE/DFE/slicer settings, VCO calibration state, CDR/DPLL controls, LBERT counters, analog test bus selections, and raw memory-window data.
- Several fields are explicit status fields rather than controls, such as MPLL FSM/calibration readiness, RTUNE status, TX/RX ACK/LOS/VALID/adaptation status, VCO calibration done/correct/up flags, CDR gain status, RX analog status, and stat-counter completion bits.
- Override-enable fields are common. They are stateful hardware gates that decide whether the corresponding register bits drive the PHY or whether normal controller logic owns the signal.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`, `mxgpu_ai.c`, `psp_v3_1.c`, `pm/powerplay/hwmgr/vega10_inc.h`, `pm/powerplay/hwmgr/vega12_inc.h`, and `display/dc/resource/dce120/dce120_resource.c` include NBIO 6.1 offset and/or shift-mask headers in this tree.
- The matching register-address dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_offset.h`; this chunk only supplies field positions and masks.
- The matching reset/default-value dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_default.h`, which contains default values for many of the same `DWC_E12MP_PHY_X4_NS_X4_1` registers.
- Runtime access depends on AMDGPU register helpers and SMN/MMIO access macros outside this chunk. Those helpers provide read/write/update behavior; this header supplies only constants.
- Hardware semantics depend on the generated NBIO 6.1 register database. The file itself does not explain legal values, sequencing requirements, or units for timing fields.

## Risks And Invariants

- Numeric fidelity is the main invariant. A single wrong shift or mask can silently corrupt PHY programming while preserving C syntax and macro names.
- Shift/mask pairs must stay synchronized. The mask should cover the bit range implied by the shift and field width; reserved masks should continue to cover unused bits.
- The visible range begins mid-register. Local validators must not report the extra visible `MPLLA_*_MASK` macros as orphaned just because their earlier `__SHIFT` partners are in the previous chunk.
- Repeated MPLLA/MPLLB and TX/RX pstate blocks are intentionally similar. Copy errors can compile but swap PLL A/B behavior, TX/RX behavior, or P0/P0S/P1/P2 state programming.
- `LANEX` is a template-style lane namespace rather than a specific numbered lane in this chunk. Consumers or generators must bind it consistently to concrete lane instances elsewhere.
- Reserved and `NC*` fields are still part of the generated ABI. Consumers should not repurpose or write arbitrary values to these fields without hardware documentation.
- Override bits are high risk because setting them can bypass normal controller ownership of PLL, TX, RX, calibration, or analog signals.
- Raw common memory window `DATA` fields are full-width masks. They require the corresponding offset/header context to know which memory word is being accessed.

## Unresolved Cross-Chunk References

- Lines before 78914 contain the start of `DWC_E12MP_PHY_X4_NS_X4_1_SUPX_DIG_ANA_MPLLA_OVRD_OUT`, including its comment and early `__SHIFT` definitions.
- Lines after 81270 continue the raw common memory block with `RAWCMNX_DIG_MEM_CMN2_B0_R9` and later PHY register masks, so this chunk does not close the larger generated section.
- The matching `nbio_6_1_offset.h` entries are outside this chunk and are required to map these field definitions to actual register addresses.
- The matching `nbio_6_1_default.h` entries are outside this chunk and are required to compare these field masks against reset/default values.
- Runtime users that sequence PLL, RTUNE, lane pstate, VCO calibration, RX adaptation, and analog measurement operations are outside this header; the chunk only exposes field-level constants.
- The generator source and hardware register database are not visible, so legal value ranges beyond mask widths, timing units, and reserved-field policies remain external.
