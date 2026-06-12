# Chunk Research: chunk_d6e7e788368c_0038

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 90809-93217

## Scope

This chunk is a generated bitfield mask/shift slice for AMD DCN 3.2 `C20_PHY_CR1` PHY registers. It contains only preprocessor `#define` constants and register-block comments; there are no functions, types, storage objects, include directives, or conditional compilation directives in this range.

The chunk starts inside the `C20_PHY_CR1_SUP_DIG_MPLLB_UPLL_PWR_CTL_STAT` register at the `MPLL_PCLK_EN` shift field, after earlier fields for `FSM_STATE`, `MPLL_R_LANES`, and `MPLL_L_LANES` were defined in the previous chunk. It ends inside `C20_PHY_CR1_LANE0_DIG_ANA_XF_TX_STAT_EQ_OUT_2`, defining only `TX_ANA_LEG_PULL_DIR_15_0__SHIFT`; the corresponding mask and following TX equalization output fields continue after this chunk.

The visible register families cover:

- Supervisor digital MPLLB UPLL power-control status, power-up timing, analog DAC status, spread-spectrum control, and SSC configuration.
- Supervisor digital/analog cross-interface status and overrides for bandgap, reference clock, support analog controls, MPLLA/MPLLB analog controls, PMIX, rtune, tune, and CREG fields.
- Raw common digital control, clock gating, common status, MPLL configuration, ATE ALU access, firmware/static configuration status, fraction update controls, CTLE offset configuration, CREG access, context restore/select/configuration, and common AON controls.
- Always-on tuning, recalibration, power-gating, supervisor, SRAM, firmware version, metadata, APB, support-control/status, and rtune result registers.
- Lane 0 ASIC-side lane/TX override and status fields.
- Lane 0 TX power-state, power-up timing, control/status, DCC, statistics, clock alignment, LBERT, level calculation, FIFO, analog TX override, DCC calibration, equalization override, and TX analog status fields.

## APIs And Data Defined

The API surface is macro-only. Each field is exported as a pair of constants using the generated naming convention:

- `REGISTER__FIELD__SHIFT` gives the bit offset within the register.
- `REGISTER__FIELD_MASK` gives the pre-shifted bit mask, usually a 16-bit value with an `L` suffix.

Most registers in this chunk use complete shift/mask pairs. Boundary exceptions are important: the opening `MPLLB_UPLL_PWR_CTL_STAT` register is missing its first three shift definitions in this chunk, and the ending `TX_STAT_EQ_OUT_2` register has only the first shift definition here.

The largest visible field groups define bit layouts for:

- PLL enable, reset, calibration, lock, output, feedback, lane-sync, power-up timing, DAC, SSC fraction/ramp, and bypass/clock-select state.
- Analog crossbar status and override controls, where `*_OVRD_OUT*` registers pair value fields with `*_OVRD_EN` enable bits.
- MPLLA/MPLLB CREG and context configuration fields, including feedback divisors, clock enables, fractional controls, calibration/tuning banks, and recalibration selection.
- AON SRAM, supervisor, power-gate, firmware version, metadata, APB configuration, and status fields.
- Lane 0 TX state: P0/P0S/P1/P2 power-state encoding, data/serial/refgen/loopback clocks and resets, RX detect, DCC calibration controls, stat counters, LBERT pattern selection, FIFO test controls, and analog TX equalization/termination fields.

There are no callable APIs here. Consumers include this header and pass these constants to AMDGPU/DCN register helpers, typically through macro wrappers that combine a field value with a mask and shift for read-modify-write, bit extraction, or register initialization tables.

## Control Flow

This chunk has no runtime control flow. It is a flat sequence of preprocessor definitions.

The effective runtime sequencing is external and encoded by register consumers rather than by this file. For example, power-up code may program MPLL timing and assert enables before polling lock/status bits; lane code may select TX power states before enabling clocks and data; calibration code may write override enables, trigger self-clearing load/control bits, and then read status or result fields. This chunk only names the bit positions used by that external sequencing.

The register order suggests a hardware progression from common/supervisor PLL and AON configuration into lane 0 TX control/status, but there are no loops, branches, locking rules, retry policies, or timeout semantics in the header itself.

## State And Data Effects

The macros allocate no memory and perform no I/O by themselves. They describe hardware state that other code can observe or mutate:

- MPLLB UPLL fields expose PLL power, reset, calibration, feedback/output clocks, lock, lane synchronization, spread spectrum, and power-up/down timing.
- Supervisor analog fields expose bandgap/reference/rtune controls, MPLLA/MPLLB analog enable/reset/output/PMIX/divider/standby state, and low-level analog CREG tuning.
- Raw common fields expose shared PHY control, clock gating, firmware/static configuration status, ATE ALU windows, context restore, CTLE offsets, MPLL fraction updates, and common calibration status.
- AON fields expose persistent calibration/tune banks, SRAM gating and address windows, firmware/raw version values, metadata location, power-gate overrides, supervisor controls, and rtune captured values for multiple banks/lanes.
- Lane 0 fields expose ASIC-to-PHY TX override paths, lane/TX input and output status, TX power states, TX DCC calibration, statistics counters, clock alignment status, LBERT pattern control, FIFO controls, and analog TX equalization/termination/readback.

Because these constants are masks and shifts rather than register addresses, they depend on companion address macros elsewhere to identify which MMIO or indexed register is being accessed. Incorrect pairing of this header with a mismatched address header would silently target the right bit positions in the wrong registers.

## Dependencies

The direct dependency is the C preprocessor. The generated constants are consumed by AMDGPU display/PHY code and by generated register access tables that understand the AMD mask/shift naming convention.

Important external dependencies include:

- Matching DCN 3.2 register address headers, likely the corresponding `dcn_3_2_0_d.h`, which define the register offsets for these `C20_PHY_CR1_*` names.
- AMDGPU/DCN register helper macros and functions that combine `*_MASK` and `*__SHIFT` constants for read/write/extract operations.
- Hardware sequencing code for MPLL/UPLL bring-up, AON calibration, context restore, lane power-state switching, TX DCC/statistics, clock alignment, and analog equalization.
- Adjacent chunks in this same generated header for the incomplete opening and closing register definitions and for other lanes/PHY instances.
- The AMD ASIC register database or generator that defines the authoritative bitfield layout. Manual edits in this file would be risky unless the generator input is updated too.

## Risks And Invariants

The main invariant is that each mask must match the width and position implied by its paired shift. The visible definitions generally follow 16-bit register layouts, with reserved masks filling unused high bits. Consumers should not treat reserved fields as writable feature bits.

Override registers commonly use a value field adjacent to an `OVRD_EN` bit. Setting only the value field without enabling the override, or leaving an override enable asserted after calibration/debug use, can make PHY behavior diverge from firmware or hardware state-machine control.

Several controls are self-clearing or clock/load related by name, such as `*_LOAD_CLK`, `*_SELF_CLR_DISABLE`, `*_FRAC_UPDATE`, and calibration control fields. Driver code must preserve the expected pulse/clear semantics outside this header.

The line-range boundaries split register definitions. Any per-file merge must not infer that `MPLLB_UPLL_PWR_CTL_STAT` or `TX_STAT_EQ_OUT_2` are fully described by this chunk alone.

The macros are specific to `C20_PHY_CR1`, lane 0, and DCN 3.2. Reusing them for another PHY revision, CR instance, or lane without checking aliasing/generation patterns can corrupt unrelated PHY state.

The file is generated and very large. Deduplicating names by similar field labels, sorting definitions, or normalizing reserved fields can break consumers that rely on exact generated symbol names.

## Unresolved Cross-Chunk References

- The earlier fields and comment header for `C20_PHY_CR1_SUP_DIG_MPLLB_UPLL_PWR_CTL_STAT` begin before line 90809.
- The mask and remaining fields for `C20_PHY_CR1_LANE0_DIG_ANA_XF_TX_STAT_EQ_OUT_2`, plus later TX analog status input/CREG fields, continue after line 93217.
- Register address definitions for every field named here are outside this chunk.
- Call sites that program MPLLB, AON calibration, supervisor analog controls, lane 0 TX power, TX DCC, LBERT, FIFO, and equalization are outside this header.
- Equivalent lane 1+ or other PHY/CR instance definitions are outside this range, so this chunk alone cannot establish whether lane 0 fields are copied uniformly across all lanes.
- The generator metadata and hardware documentation that explain legal values for multi-bit fields such as data rates, power states, CTLE offsets, tune banks, CREG values, and PMIX controls are not visible here.
