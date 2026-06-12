# Chunk Research: chunk_12bd46210b16_0036

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 83479-85853

## Scope

This chunk is a generated-style slice of the AMD DPCS 4.2.2 shift/mask register header. It contains only C preprocessor register-field constants: no functions, structs, enums, storage objects, conditionals, or executable code are present in the requested range.

The range contains 2,136 visible `#define` lines grouped under 237 visible register/comment headers. The content starts at the final reserved mask for `DPCSSYS_CR3_RAWLANEX_DIG_IRQ_CTL_RX_ADAPT_DIS_IRQ`, then covers CR3 raw-lane interrupt, PMA/PCS bridge, TX/RX control, and ATE/override fields. It then crosses the `addressBlock: dpcssys_cr4_rdpcstxcrind` boundary and covers CR4 supervisor/common PLL, analog, RTUNE, lane0 ASIC, TX power, TX test, and RX statistic fields. The chunk ends inside the mask list for `DPCSSYS_CR4_LANE0_DIG_RX_STAT_STAT_CTL1`; several masks for that register are outside the requested range.

## APIs And Data Defined

The exported API is the generated macro convention:

- `DPCSSYS_CR3_*__<FIELD>__SHIFT` and `DPCSSYS_CR4_*__<FIELD>__SHIFT` define field bit positions.
- `DPCSSYS_CR3_*__<FIELD>_MASK` and `DPCSSYS_CR4_*__<FIELD>_MASK` define field masks.
- Values are numeric constants, mostly 16-bit register layouts expressed as `0x...L` masks with reserved fields explicitly represented.

Major visible register families:

- CR3 raw-lane interrupt control: RX reset/request/rate/P-state/adaptation interrupt clear bits, TX reset/request interrupt state and clear bits, lane transceiver-mode, RX PH2 calibration, RX-to-TX serial loopback, DCC on-demand interrupt, and aggregate interrupt masks in `IRQ_MASK` and `IRQ_MASK_2`.
- CR3 raw-lane PMA bridge fields: lane and supervisor MPLLA/MPLLB override inputs/outputs, TX/RX request/reset/data-enable override outputs, TX/RX PMA ACK readbacks, lane RTUNE request/ack, MPHY PWM/termination/async overrides, and RX adaptation IQ phase-map override.
- CR3 raw-lane digital TX/RX controls: TX FSM and clock controls, TX DCC continuous status, OCLA/upstream OCLA selectors, RX FSM control, RX loss-of-signal mask, RX data-enable override, OFFCAN/adaptation continuous status, and RX upstream OCLA.
- CR3 raw-lane PCS/ATE fields: ATE RX/TX override input banks, master MPLL loop controls, ATE RX extension banks, RX override output, and TX override input bits for test, loopback, data path, PCS TX/RX controls, EQ update, RXDET, and ACJTAG-facing signals.
- CR4 supervisor digital common fields: IDCODE low/high, reference-clock and MPLLA/MPLLB div/HDMI clock overrides, MPLLA/MPLLB digital override banks, SSC peak/step-size and fractional-N fields, charge-pump override fields, supervisor override inputs/outputs, prescaler controls, debug fields, and ASIC input mirrors.
- CR4 supervisor analog fields: prescaler and RTUNE analog controls, bandgap controls, MPLLA/MPLLB analog miscellaneous, override, ATB, control, and reserved registers.
- CR4 MPLL power/control and clock/reset fields: MPLLA/MPLLB MPLL power override/status, DAC max range, lock and gearshift timers, PCLK stable timers, calibration override, analog DAC output, SSC spread type, bandgap/reference power-up timers, and reference VPHUD controls.
- CR4 RTUNE and digital-to-analog supervisor outputs: RTUNE debug/config/status/set/stat/counter fields, TX calibration code, MPLLA/MPLLB digital-to-analog override outputs, RTUNE override output, analog status, bandgap override output, and PMIX override outputs.
- CR4 lane0 digital ASIC fields: lane, TX, and RX override inputs/outputs; TX/RX ASIC input/output mirrors; TX P-state/rate/width/request/reset/equalization/data-enable paths; RX termination/retimer output fields; and later TX override extension banks.
- CR4 lane0 TX power/test fields: TX P-state programming for P0, P0S, P1, and P2; TX power-up timing registers; DCC CR bank address/data; DCC DAC control/range/select/ack/address; TX clock alignment; and TX LBERT mode/pattern/error trigger controls.
- CR4 lane0 RX statistic fields: statistic load value, data mask, pattern-match controls, statistic control registers, sample/counter enables, clocking, pause, data delay, and validity-loss controls visible through the partial `STAT_CTL1` register.

## Control Flow

There is no runtime control flow in this header slice. The only ordering is generated register-map order:

1. Finish a CR3 raw-lane interrupt status register that began before this chunk.
2. Define CR3 raw-lane interrupt, PMA bridge, TX/RX control, and ATE/PCS override fields.
3. Enter the CR4 indexed address block and define supervisor/common digital, analog, PLL, RTUNE, and digital-to-analog bridge fields.
4. Define the beginning of CR4 lane0 digital ASIC, TX power/test, and RX statistic field layouts.

Runtime sequencing is implemented by external AMD display code. Typical consumers include the matching offset macro, combine an `ixDPCSSYS_*` register index with these `_SHIFT`/`_MASK` field constants, then use register helpers to encode, update, poll, or decode hardware state.

## State And Data Effects

This chunk has no direct side effects. It does not read or write MMIO, allocate memory, mutate driver state, or synchronize with hardware.

The constants indirectly define how later display driver code interprets DPCS register state. When paired with matching offsets, fields in this chunk can affect or report:

- CR3 raw-lane interrupt masking and write-one-to-clear style interrupt servicing for RX/TX reset/request/rate/P-state/adaptation, lane mode, PH2 calibration, loopback, and DCC events.
- PMA/PCS handshake state such as request/reset/data-enable overrides, ACK bits, MPLLA/MPLLB state selection, lane RTUNE request/ack, MPHY PWM/termination controls, and RX adaptation phase-map forcing.
- Common CR4 PLL behavior, including MPLLA/MPLLB enable, dividers, VCO/fractional-N/SSC controls, charge-pump values, MPLL power state, lock status, calibration, timers, and spread type.
- CR4 analog supervisor state, including bandgap, prescaler, RTUNE, MPLLA/MPLLB analog controls, ATB routing, PMIX, and digital-to-analog override outputs.
- CR4 lane0 link/PHY state, including TX/RX request/reset, power-state programming, TX data enable, equalization coefficients, rate/width fields, DCC DAC access, LBERT test mode, and RX statistic collection.

Many fields occur as value/enable pairs, for example `*_OVRD_VAL` with `*_OVRD_EN`, or data fields with an explicit update/enable bit. Consumers must generally program both the value and enable/update fields to force hardware behavior.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h` provides matching `ixDPCSSYS_*` indexed-register offsets. This chunk supplies field layouts only. For example, the matching offset header defines `ixDPCSSYS_CR3_RAWLANEX_DIG_IRQ_CTL_RX_RESET_IRQ_CLR`, `ixDPCSSYS_CR4_SUP_DIG_IDCODE_LO`, and `ixDPCSSYS_CR4_LANE0_DIG_RX_STAT_STAT_CTL1`.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c` directly includes both `dpcs/dpcs_4_2_2_offset.h` and `dpcs/dpcs_4_2_2_sh_mask.h`, making DCN 3.1.5 resource setup a direct in-tree consumer of this generated register API.
- AMD display register helper macros and tables depend on exact `_SHIFT` and `_MASK` spelling for token-pasted field access.
- The hardware register database or generator is an external dependency. The chunk's repeated register families and lane/CR patterns indicate generated metadata; this slice alone cannot prove reset defaults, legal field values, timing requirements, or write semantics.
- Neighbor DPCS headers for other revisions, such as `dpcs_4_2_0_sh_mask.h` and `dpcs_4_2_3_sh_mask.h`, are useful for comparison but are not interchangeable contracts.

## Risks And Invariants

- Boundary risk: line 83479 is only the final reserved mask for `DPCSSYS_CR3_RAWLANEX_DIG_IRQ_CTL_RX_ADAPT_DIS_IRQ`; that register's comment, shifts, and active mask start before this chunk.
- Boundary risk: line 85853 stops in `DPCSSYS_CR4_LANE0_DIG_RX_STAT_STAT_CTL1`. Masks for `STAT_CLK_EN`, `DATA_DLY_SEL`, `VLD_LOSS_CLR`, and `VLD_CTL` continue after the requested range.
- Shift/mask pairs must stay aligned by register and field name. A one-bit mismatch can make consumers corrupt adjacent fields during read-modify-write operations.
- Reserved masks are part of the hardware contract. Removing or ignoring `RESERVED_*` fields can cause code to overwrite undefined or silicon-owned bits.
- Interrupt and clear fields require hardware-specific write semantics. The names suggest status and clear registers, but the header does not encode whether a field is read-only, write-one-to-clear, self-clearing, or level-sensitive.
- Override value/enable pairs are easy to misuse: enabling an override with a stale value can force an unintended PHY state, while setting only the value may have no effect.
- PLL, bandgap, RTUNE, DCC, TX power-state, and RX statistic fields are hardware-critical. Incorrect masks can affect link training, clock generation, calibration, signal detect, test mode, loopback, and status polling.
- The macro namespace is global after inclusion. Mixing incompatible DPCS revision headers in one translation unit could create duplicate names or use the wrong field layout for a register offset.
- Repeated CR/lane families make copy or generation drift hard to audit manually because many names differ only by `CR3`, `CR4`, `LANE0`, `RAWLANEX`, or MPLLA/MPLLB.

## Unresolved Cross-Chunk References

- The file header, include guard, earlier CR3 raw-lane register groups, and the start of `DPCSSYS_CR3_RAWLANEX_DIG_IRQ_CTL_RX_ADAPT_DIS_IRQ` are before this chunk.
- The CR3 raw-lane block continues from prior chunks; semantics for earlier RX reset/request/rate/P-state/adaptation interrupt status registers are only partially visible here.
- The CR4 address block begins inside this chunk, but earlier global context explaining how CR blocks map to ports/instances is outside the range.
- `DPCSSYS_CR4_LANE0_DIG_RX_STAT_STAT_CTL1` continues after line 85853 with additional masks and is not complete in this chunk.
- The following CR4 lane0 RX statistic counters and later lane0/other-lane digital/analog fields are outside the range.
- Matching `ixDPCSSYS_*` offsets are outside this source file in `dpcs_4_2_2_offset.h`; absolute indexed-register addressing cannot be validated from this chunk alone.
- Legal values, reset defaults, polling sequences, delay requirements, and read/write permissions for the visible fields require consumer code or hardware documentation outside this chunk.
