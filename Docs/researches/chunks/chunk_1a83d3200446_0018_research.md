# Chunk Research: chunk_1a83d3200446_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 40611-42974

## Scope

This chunk is a generated AMD DPCS 4.2.2 register shift/mask header segment. It contains only C preprocessor register-field constants and register-name comments. There are no functions, structs, variables, executable statements, loops, or branches.

The range starts at the final mask of `DPCSSYS_CR1_SUPX_ANA_RTUNE_CTRL`, after that register's comment and shifts appeared in the previous chunk. It then covers the CR1 supervisor analog/digital blocks, including bandgap/reference controls, MPLLA/MPLLB analog and digital power/control/status/timer/calibration fields, clock/reset timing, RTUNE controls/status, and analog override output/status fields. The second large section covers CR1 `LANEX` digital/analog lane-interface definitions: ASIC override/input/output handoff, TX/RX power controls, TX DCC controls, RX VCO calibration, CDR/DPLL/adaptation/statistics controls, MPHY controls, and analog TX/RX override outputs. The chunk ends at the first shift definition for `DPCSSYS_CR1_LANEX_DIG_ANA_RX_DAC_CTRL`; the rest of that register is in the next chunk.

Within the requested line range there are 2,136 `#define` lines: 1,079 `__SHIFT` macros and 1,057 `_MASK` macros. There are 228 visible register comment blocks, split between 78 `DPCSSYS_CR1_SUPX_*` blocks and 150 `DPCSSYS_CR1_LANEX_*` blocks.

## API Surface

The exported API is the generated macro namespace consumed by AMDGPU register access helpers:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These constants define bit positions and masks for packed DPCS CR1 hardware registers. Most masks are 16-bit-shaped values within `0x0000FFFFL`, with reserved high-byte ranges such as `RESERVED_15_8_MASK` and occasional wider-looking formatting from the generated header.

The `DPCSSYS_CR1_SUPX_ANA_*` section exposes analog supervisor controls:

- Bandgap/reference selection and measurement routing: `ANA_BG1`, `ANA_BG2`, `ANA_BG3`, and `ANA_SWITCH_PWR_MEAS`.
- MPLLA/MPLLB analog controls: `MISC1`, `MISC2`, `OVRD`, `ATB1-3`, `CTR1-5`, and `RESERVED1-2` for each MPLL.
- Fields cover PLL enable/reset/calibration override pairs, feedback-clock enable, RC/filter controls, voltage reference controls, charge-pump and SPO controls, PMIX/bypass controls, ATB measurement selectors, and reserved or NC bit ranges.

The `DPCSSYS_CR1_SUPX_DIG_*` section exposes digital supervisor controls:

- MPLLA/MPLLB power-control override, status, DAC max-range, timer, pclk-stable timer, calibration, analog-DAC output, and SSC spread-type field layouts.
- Clock/reset power-up timing for bandgap and reference/VPHUD paths.
- RTUNE debug/config/status/set/stat/count fields for RX, TXDN, and TXUP calibration or measurement values.
- Digital-to-analog override output fields for MPLLA/MPLLB, RTUNE, bandgap, PMIX, and analog status readback.

The `DPCSSYS_CR1_LANEX_DIG_ASIC_*` section exposes lane handoff and override fields:

- Lane-level ASIC override input, TX override inputs/outputs, RX override inputs/outputs, equalization override inputs, CDR/VCO ASIC inputs, and ASIC input/output status.
- Fields cover reset/request, pstate, low-power detect, width/rate, MPLL selection/enable, master MPLL A/B state and override enable, detect-RX request, data-valid/data-enable, loopback and beacon controls, RX adaptation controls, FOM/equalization handoff, calibration/VCO signals, and reserved ranges.

The `DPCSSYS_CR1_LANEX_DIG_TX_*` and `DPCSSYS_CR1_LANEX_DIG_RX_*` sections expose lane power, calibration, CDR, adaptation, and statistic controls:

- TX power states `P0`, `P0S`, `P1`, and `P2`, TX power-up timers, DCC bank/address/data/DAC controls and acknowledgements, TX clock alignment, and TX LBERT controls.
- RX power states `P0`, `P0S`, `P1`, and `P2`, RX power-up timers, VCO calibration controls/timers/status, RX alignment mask, RX LBERT controls/error status, CDR controls/status, DPLL frequency/bounds, adaptation configuration/status, DFE tap status and offsets, slicer controls, adaptation reset, DAC selector controls, CR bank access, and RX statistic match/control/count registers.
- MPHY RX PWM, RX termination low-speed control, and PWM clock-stable count fields.

The final `DPCSSYS_CR1_LANEX_DIG_ANA_*` section exposes analog override output field layouts:

- TX analog control override output, TX termination-code override and clocking, TX EQ override outputs 0-5, RX control/power/VCO override outputs, and RX calibration controls.
- The chunk only begins `RX_DAC_CTRL`; only `RX_ANA_CAL_DAC_CTRL__SHIFT` is visible before the boundary.

## Control Flow

There is no software control flow in this chunk. Runtime control flow comes from driver code that includes this header and uses these constants in register read, write, and read-modify-write sequences.

The implied usage pattern is:

1. Select the matching DPCS 4.2.2 register address from the companion offset/address header.
2. Use this chunk's `__SHIFT` macro to position a field value and `_MASK` macro to isolate or preserve that field.
3. Combine the constants with AMDGPU register helpers, typically field-set or field-get helpers.
4. Apply the correct CR1 supervisor, MPLL A/B, or lane-interface register name while programming PHY/link bring-up, power transitions, calibration, diagnostics, or test/override paths.

The visible hardware flow is data- and register-order oriented rather than algorithmic: supervisor analog defaults and PLL controls precede digital MPLL power/status/timers, RTUNE and analog override outputs follow, and then the lane interface progresses through ASIC handoff, TX/RX power and calibration, RX adaptation/statistics, MPHY, and final analog override outputs.

## State And Side Effects

The macros themselves create no runtime state and have no side effects. They only populate the C preprocessor namespace with numeric constants.

When consumed by driver code, the fields represent mutable or observable hardware state, including:

- Supervisor analog state: bandgap/reference routing, RTUNE reference selection, ATB measurement switches, MPLL calibration/enable/reset overrides, feedback-clock enables, PLL filter/charge-pump/SPO controls, PMIX/bypass controls, and analog status/override outputs.
- Supervisor digital state: MPLL power-control override and status bits, lock/calibration status, DAC max-range and output codes, timer thresholds, pclk-stable timing, SSC spread-type settings, clock/reset power-up timing, RTUNE debug/config/count/set/status values, and TX calibration codes.
- Lane ASIC handoff state: TX/RX pstate, reset/request, rate/width, MPLL selection and enable, master MPLL state, detect-RX request, data-valid/data-enable, loopback, beacon, low-power detect, RX adaptation and equalization signals, CDR/VCO controls, and override-enable/value pairs.
- TX/RX lane control state: TX power-state settings and timers, DCC DAC programming/acknowledgement, TX clock alignment/LBERT state, RX power-state settings and timers, VCO calibration controls/status, CDR/DPLL settings, adaptation algorithm configuration, DFE tap status, slicer offsets, statistic match/control/count registers, and MPHY PWM/termination controls.
- Analog override state: TX analog enable/reset/clock/rate/termination/EQ override outputs and RX analog control, power, VCO, and calibration override outputs.

Most registers are packed bitfields. Consumers must preserve unrelated bits during read-modify-write unless a hardware-specific sequence explicitly permits a full-register write. Reserved and NC masks document occupied ranges but do not make those bits safe to program.

## Dependencies

This header segment depends on the rest of `dpcs_4_2_2_sh_mask.h` for include guards, generated-file context, and register groups outside this line window. It also depends on companion offset/address headers, especially `dpcs_4_2_2_offset.h`, to map these shift/mask constants to actual MMIO register addresses.

Runtime consumers are AMDGPU DPCS/display PHY code and register helper macros that compose values from `_MASK` and `__SHIFT`. Meaningful call sites are expected around DisplayPort/PHY PLL setup, supervisor power-up, bandgap/reference control, RTUNE calibration, TX/RX lane power sequencing, CDR/VCO calibration, adaptation/equalization control, link diagnostics, LBERT/statistics, MPHY behavior, and ATE or debug override paths.

The chunk is generated data. It does not encode reset values, access permissions, legal enumerations, polling requirements, write-one-to-clear behavior, timing delays, power-domain constraints, or reserved-bit write rules. Those semantics must come from the hardware register database/specification and surrounding AMDGPU driver code.

## Risks And Invariants

- Boundary incompleteness is real: line 40611 is only the final `RESERVED_15_8_MASK` for `DPCSSYS_CR1_SUPX_ANA_RTUNE_CTRL`, while line 42974 is only the first shift macro for `DPCSSYS_CR1_LANEX_DIG_ANA_RX_DAC_CTRL`.
- Shift/mask pairing is mandatory. A field's `__SHIFT` and `_MASK` must come from the same register, supervisor block, MPLL A/B instance, or `LANEX` group.
- Similar names differ by layer and direction, such as ASIC vs ANA, TX vs RX, `OVRD_IN` vs `OVRD_OUT`, control vs status, and MPLLA vs MPLLB. Mixing them can compile cleanly while targeting the wrong hardware bit.
- Many fields are override-enable/value pairs. Setting an override enable with a stale override value, or writing a value without enabling the override path, can produce misleading or ineffective hardware behavior.
- Status, ack, clear, and control fields are not distinguished by type in this header. The mask name alone does not define read-only, write-one-to-clear, self-clearing, or sticky semantics.
- Reserved, NC, and full-range masks should not be inferred as writable. They are register-layout metadata, not permission declarations.
- Masks use `L` suffix constants and high-bit ranges within 16-bit register layouts. Callers should preserve unsigned 16/32-bit register semantics when shifting, complementing, or combining masks.
- Generated-header mistakes are high impact because wrong masks or shifts would generally still compile and could alter PHY PLL, calibration, link power, CDR/adaptation, or diagnostics behavior at runtime.

## Unresolved Cross-Chunk References

- Previous chunk is needed for the start of `DPCSSYS_CR1_SUPX_ANA_RTUNE_CTRL`, including its comment, shift macros, and preceding masks before the final reserved mask at line 40611.
- Earlier chunks are needed for file-level include guards, licensing/generated metadata, and any CR1 supervisor register groups preceding RTUNE.
- Next chunk is needed for the rest of `DPCSSYS_CR1_LANEX_DIG_ANA_RX_DAC_CTRL`, including its reserved shift and mask definitions.
- Later chunks are needed for the following RX DAC override/selector, RX AFE, CTLE, scope, and any remaining CR1 lane analog/digital register groups.
- Companion offset/address headers are required to map these field definitions to actual DPCS 4.2.2 registers.
- Driver call sites outside this header are required to identify actively programmed fields, diagnostic-only fields, reserved-bit preservation rules, interrupt/statistic semantics, self-clearing clocks, and required PLL/RTUNE/CDR/adaptation sequencing.
