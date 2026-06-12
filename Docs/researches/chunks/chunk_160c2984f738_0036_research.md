# Chunk Research: chunk_160c2984f738_0036

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`  
Line range: 83477-85850

## Scope And Shape

This chunk is a generated AMD DPCS 4.2.0 register shift/mask header slice. It contains preprocessor constants only: approximately 2,137 `#define` entries and 235 register-heading comments. There are no functions, structs, enums, include directives, or executable statements in this range.

The chunk begins in the middle of `DPCSSYS_CR3_RAWLANEX_DIG_PMA_XF_RX_OVRD_OUT` and later crosses into a new commented address block at line 83763, `dpcssys_cr4_rdpcstxcrind`. From there it defines CR4 supervisor, analog, lane0 ASIC, TX power-control, RX statistic, and lane0 analog TX masks. The last line starts `DPCSSYS_CR4_LANE0_DIG_ANA_TX_OVRD_OUT_2`, so that register's remaining fields continue in the next chunk.

## APIs And Exports

The public surface is a macro API for register field packing/extraction. For each register field, the header exports a pair:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These constants are expected to be consumed by DRM/AMD register helpers that combine a register value with a field mask and shift. The `L` suffix on masks keeps these as long integer constants in C preprocessor expressions.

Visible exported macro families include:

- CR3 raw lane/X PCS/PMA field definitions for RX PMA acknowledgements, lane rtune request/acknowledge, MPHY PWM/term overrides, TX/RX FSM control, TX/RX OCLA, PCS ATE RX/TX override inputs, master MPLL loopback, and PCS RX/TX override fields.
- CR4 supervisor digital definitions under `DPCSSYS_CR4_SUP_DIG_*`, including IDCODE fields, reference-clock overrides, MPLLA/MPLLB divider and HDMI clock overrides, MPLL override inputs, SSC peak/stepsize registers, CP/GS controls, supervisor override in/out, prescaler/lvl controls, ASIC input status mirrors, MPLL power-control status/timers/calibration, clock/reset power-up timing, rtune configuration/statistics, and analog override/status bridges.
- CR4 supervisor analog definitions under `DPCSSYS_CR4_SUP_ANA_*`, including prescaler, rtune, bandgap, MPLLA/MPLLB miscellaneous/override/ATB/control/reserved fields.
- CR4 lane0 digital ASIC definitions under `DPCSSYS_CR4_LANE0_DIG_ASIC_*`, including lane-level, TX/RX override in/out, and ASIC in/out status fields.
- CR4 lane0 TX power/control definitions under `DPCSSYS_CR4_LANE0_DIG_TX_PWRCTL_*`, including P-state encodings for P0/P0S/P1/P2, power-up timers, and DCC DAC bank/address/control/range/selection/ack fields.
- CR4 lane0 RX statistic definitions under `DPCSSYS_CR4_LANE0_DIG_RX_STAT_*`, including pattern/mask match controls, sample/stat counters, statistic control bits, and stop control.
- CR4 lane0 analog TX definitions under `DPCSSYS_CR4_LANE0_DIG_ANA_*`, including TX analog override, termination-code override, EQ override, analog status, DCC DAC override, and the beginning of TX override out 2.

## Control Flow

There is no runtime control flow. Ordering is still semantically important because generated register headers normally follow hardware register order and are paired with sibling address headers. The control-like relationships visible in the names are hardware state-machine and calibration controls rather than C logic:

- TX/RX FSM macros expose policy bits for allowing RX detect in P2/P1/P0S/P0 and enabling RX control FSM behavior.
- MPLLA/MPLLB power-control macros expose override, status, lock, timer, calibration, and DAC fields that driver code may poll or program in a required hardware sequence.
- RTUNE macros expose request, acknowledge, code, count, and status fields. Correct use likely requires coordination between request bits and acknowledge/status fields.
- DCC and analog TX macros expose selection, load, acknowledgement, calibration range/control, and override-enable fields. These are likely used by low-level link bring-up, calibration, or diagnostics code.

## State Modeled By The Chunk

The chunk models hardware register state, not software-owned state. Major state categories visible here are:

- Override state: many fields are paired as value plus `_OVRD_EN` or `_OVRD_EN_MASK`, indicating software can force hardware signals such as clocks, resets, data enables, PWM signals, P-state, LPD, MPLL state, RTUNE controls, and analog controls.
- Status/acknowledge state: fields such as `ACK`, `RTUNE_ACK`, MPLL power-control status bits, DCC DAC acknowledgements, RX detect results, calibration results, and RX stat counters expose hardware feedback.
- Timing/count state: power-up times, stable timers, lock timers, wait counts, sample counts, mask counts, calibration counters, and prescaler/divider settings appear throughout the CR4 supervisor and lane0 sections.
- Analog tuning state: bandgap, MPLL control, spread-spectrum clocking, charge-pump/GS, EQ pre/post/leg-pull, termination code, and DCC calibration fields are represented as bit ranges.
- Reserved state: almost every register includes `RESERVED_*` masks. These are exported but risky to write unless callers preserve existing values or use documented reset values.

## Dependencies And Integration

This header chunk depends on generated naming consistency with adjacent AMDGPU ASIC register headers:

- A companion address/offset header should define register addresses with matching base names, while this `_sh_mask.h` file defines only bit positions and masks.
- Callers normally depend on common AMD register macros/helpers to apply these constants, for example by shifting field values and masking register reads/writes.
- The generated register names encode hardware domains: `CR3_RAWLANEX`, `CR4_SUP_DIG`, `CR4_SUP_ANA`, and `CR4_LANE0_DIG_*`. Cross-file consumers must choose the matching block/instance address before applying the field masks.
- The `addressBlock: dpcssys_cr4_rdpcstxcrind` marker at line 83763 indicates that macros after it belong to a different indexed register block than the preceding CR3 raw-lane section.

No local include dependency, type dependency, or symbol dependency is introduced within this chunk because it is pure preprocessor data.

## Risks

- Chunk boundary risk: line 83477 starts after earlier `DPCSSYS_CR3_RAWLANEX_DIG_PMA_XF_RX_OVRD_OUT` fields, so a standalone reader lacks the full register definition. Line 85850 starts a new register and omits its mask and remaining fields.
- Mask/shift correctness is hardware-contract critical. Any generated typo or manual edit can silently program the wrong bit and cause link bring-up, clock, PLL, calibration, or display-output failures.
- Many fields represent override enables. Writing an override-enable bit without the paired value field, or leaving an override asserted after calibration, can conflict with hardware FSM ownership.
- Reserved masks are present as named exports. Driver code that writes full register literals using these masks may accidentally touch reserved bits unless it uses read-modify-write patterns.
- Duplicate-looking MPLLA/MPLLB and P-state families are intentionally parallel. Copy/paste use in callers can accidentally select the wrong PLL or P-state register because field names differ only by `A`/`B`, `P0`/`P0S`/`P1`/`P2`, or `IN`/`OUT`.
- Several fields span multi-register logical values, such as SSC peak/stepsize, EQ leg-pull fields, and pattern match fields split across numbered registers. Callers must assemble the complete logical value from all related fields, not only the portion visible in one macro.

## Unresolved Cross-Chunk References

- The full definition of `DPCSSYS_CR3_RAWLANEX_DIG_PMA_XF_RX_OVRD_OUT` starts before line 83477; earlier fields and the register heading are outside this chunk.
- The CR3 raw-lane context before `DPCSSYS_CR3_RAWLANEX_DIG_PMA_XF_RX_PMA_IN` is outside this chunk, so the complete sequence of CR3 PMA/PCS override registers requires previous chunks.
- The CR4 address block begins at line 83763, but its register address constants are not in this `_sh_mask.h` slice and must be resolved in a sibling address header or another chunk.
- `DPCSSYS_CR4_LANE0_DIG_ANA_TX_OVRD_OUT_2` begins at line 85849 with only `TX_ANA_FAST_START__SHIFT` visible at line 85850; its remaining shift and mask constants continue after this chunk.
- This chunk covers only `LANE0` for the CR4 lane digital/analog sections. Equivalent lane1/lane2/lane3 definitions, if present, are outside the requested range.
- The intended legal values for encoded fields such as P-state, rate, width, MPLL states, divider controls, SSC settings, RTUNE codes, DCC ranges, and EQ controls are not described here. They must come from hardware documentation, generated XML, or higher-level AMDGPU driver logic.
