# Chunk Research: chunk_3c02fc3857ab_0052

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 124985-127385

## Scope

This chunk is a generated shift/mask slice for DCN 4.1.0 DPCSSYS PHY register fields. It contains C preprocessor `#define` constants and register-name comments only; there are no functions, types, conditionals, or executable statements.

The range starts inside the tail of `DPCSSYS_CR2_RAWLANEX_DIG_FSM_FAST_RX_CONT_AFE_CAL`, then covers the rest of the CR2 raw-lane digital FSM/IRQ/PMA/PCS/TX/RX control field definitions visible in this slice. At line 125590 it switches to `addressBlock: dpcssys_cr3_rdpcstxcrind`, covering CR3 supervisor digital/analog/MPLL/RTUNE fields and the beginning of CR3 lane-0 ASIC/TX power-control fields. It ends mid-register at `DPCSSYS_CR3_LANE0_DIG_TX_PWRCTL_TX_PSTATE_P1`, after `TX_P1_ALLOW_RXDET__SHIFT` and before that register's remaining shifts and masks.

Within the requested range there are 2,177 visible `#define` lines and 221 visible register/address-block comment lines. The local API convention is:

- `REGISTER__FIELD__SHIFT` gives the field's starting bit.
- `REGISTER__FIELD_MASK` gives the packed field mask, usually for a 16-bit indirect register and usually with an `L` suffix.
- `RESERVED_*`, `NC*`, and similarly named fields document unused or not-connected bit ranges that consumers should preserve unless hardware documentation says otherwise.

## APIs And Data Defined

The public surface is a large set of preprocessor symbols for bitfield encoding/decoding. These symbols are intended to be paired with generated register offset definitions and AMD display/amdgpu register access macros that paste register and field names together.

Major visible register families include:

- CR2 raw-lane FSM and calibration status: `FAST_RX_CONT_AFE_CAL`, `FAST_FLAGS`, `CR_LOCK`, `TX_DCC_FLAGS`, `TX_DCC_STATUS`, `OCLA`, `TX_EQ_UPDATE_FLAG`, `CMNCAL_RCAL_STATUS`, and `RX_IQ_PHASE_OFFSET`.
- CR2 raw-lane IRQ controls: request/status/clear bits for RX reset, RX request, RX rate, RX pstate, RX adapt request/disable, lane transceiver mode, RX phase-2 calibration request/disable, lane RX-to-TX serial loopback, DCC on-demand, TX reset, and TX request, plus `IRQ_MASK` and `IRQ_MASK_2`.
- CR2 PMA transfer (`DIG_PMA_XF_*`) fields: lane/supervisor override inputs and outputs, TX/RX PMA interface status, lane rtune request/ack, MPHY PWM/term overrides, and RX adaptation IQ phase adjust override.
- CR2 TX/RX control fields: TX FSM timing and allow-rxdet controls, TX clock selection and async beacon wait, DCC continuous status, OCLA debug enables, RX control FSM enable, LOS mask count, RX data-enable override timing, off-cancel/adapt continuous status, and UPCS OCLA enables.
- CR2 PCS/ATE override fields: RX/TX ATE override inputs for rate, width, pstate, LPD, loopback, MPLL selection/enables, async/beacon data, detect-RX request, vboost, iboost, LOS threshold, adaptation request/continuous modes, VCO/ref load value overrides, RX valid override, TX data/async-data override, and master MPLL loop enables.
- CR3 supervisor digital fields: IDCODE low/high, reference clock and bandgap overrides, MPLLA/MPLLB divider and HDMI clock overrides, MPLLA/MPLLB programming overrides, SSC peak/step fields, charge pump overrides, supervisor and prescaler overrides, supervisor override outputs, level overrides, ASIC input mirrors, PMA version ID, MPLL power-control state/timers/calibration/DAC/SSC spread controls, clock/reset timing, RTUNE configuration/status/set/stat registers, and analog override outputs.
- CR3 supervisor analog fields: prescaler, rtune, bandgap, power-measure switch, pre-regulator/vref controls, MPLLAB misc/override/ATB/VREG/outclk/lock/CTR/PMIX controls for MPLLA and MPLLB.
- CR3 lane-0 fields: lane override, TX override input groups 0-5, TX override outputs, RX override output, lane ASIC input, TX ASIC inputs/outputs, RX ASIC output, and TX pstate definitions for `P0`, `P0S`, and the beginning of `P1`.

The chunk includes many paired override value and override enable fields, such as `*_OVRD_VAL` plus `*_OVRD_EN`, `*_OVR_VAL` plus `*_OVR_EN`, and output override groups with an `OVRD_SEL` or per-signal enable. Correct use depends on writing both the intended value and the matching enable/select bit.

## Control Flow

There is no direct runtime control flow in this chunk. It influences control flow only through consumers that include the generated sh/mask header, combine these field constants with generated register offsets, and perform MMIO or indirect-register read/modify/write operations.

Typical consuming flow is:

1. DCN 4.1.0 display code includes `dcn_4_1_0_sh_mask.h` with the relevant offset and register access headers.
2. Register helper macros paste symbolic register and field names into `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` symbols.
3. Driver code uses the shifts and masks to compose, extract, or preserve bitfields in packed hardware registers.
4. Hardware state changes occur in the DPCSSYS PHY: CR2 raw lane FSM/IRQ/PMA/PCS logic, CR3 supervisor PLL/analog/RTUNE logic, and CR3 lane-0 TX/RX control paths.

Because the constants are compile-time macros, a wrong field value usually compiles cleanly and fails only as incorrect hardware programming.

## State And Data Effects

The chunk itself has no mutable C state and performs no reads or writes. It describes mutable hardware state addressed elsewhere.

Hardware state represented in this slice includes:

- CR2 fast calibration flags, common RCAL status, TX DCC status, register/memory lock controls, and RX IQ phase offset.
- CR2 interrupt pending, clear, and mask state for RX/TX requests, resets, pstate/rate changes, adaptation transitions, loopback, phase-2 calibration, and DCC on-demand events.
- CR2 PMA and PCS override state for lane/supervisor handshakes, PWM clocks/data, termination, IQ phase maps, ATE controls, loopback, async signaling, vboost/iboost, VCO/ref calibration overrides, adaptation, LOS, RX valid, and TX data override.
- CR3 supervisor PLL state for MPLLA/MPLLB enables, dividers, multipliers, SSC, fractional update controls, HDMI clock divisions, charge-pump and gain settings, lock/power timers, calibration controls, DAC output, spread type, and output enables.
- CR3 analog support state for bandgap, prescaler, rtune, vref/pre-regulator, ATB/probe/power-measure, PLL VREG, lock, CP, PMIX, and miscellaneous MPLLAB settings.
- CR3 RTUNE state for RX/TX calibration enable, settle/result/eval/reset/ack counters, set values, stat values, and TX calibration codes.
- CR3 lane-0 TX/RX state for lane loopback, TX request/pstate/rate/width/MPLL selection, TX equalization cursors, async/beacon controls, clocks, reset, data enable, detect-RX request, lane master/repeater/clock sync controls, TX/RX ACK/valid/adaptation status, and TX pstate power enables.

Names containing `STAT`, `STATUS`, `ACK`, `OUT`, `ASIC_OUT`, `IDCODE`, `VER_ID`, `LOCK`, or `DONE` are likely status or mirror fields by convention. Names containing `OVRD`, `OVR`, `EN`, `REQ`, `CLR`, `MASK`, `CAL`, `RST`, `PWRUP_TIME`, or `PSTATE` are likely control/configuration fields. This header does not encode access permissions, reset values, timing rules, or write-one-to-clear semantics.

## Dependencies

- Direct include users of `dcn_4_1_0_sh_mask.h` in this tree include `dmub_dcn401.c`, `irq_service_dcn401.c`, `hw_translate_dcn401.c`, `hw_factory_dcn401.c`, `dcn401_clk_mgr.c`, and `dcn401_resource.c`.
- The constants depend on matching generated offset/register definitions for the same ASIC generation. The visible `DPCSSYS_*` register names also appear in generated DPCS offset/sh_mask headers for nearby generations, so consumers must use the DCN/DPCS header set selected by their register table rather than mixing generations.
- Register access depends on AMD display/amdgpu MMIO or indirect-register helpers outside this chunk.
- The source of truth is likely AMD's generated register database. This header is a generated C projection of that database, not the only semantic documentation for these fields.
- Neighboring chunks in this same source file provide the omitted start and continuation of register groups cut by the requested line range.

## Risks And Invariants

- Numeric fidelity is the key invariant. A one-bit shift or mask error can silently write the wrong packed hardware field.
- Most fields are packed into 16-bit masks. Consumers should preserve reserved/not-connected fields during read-modify-write unless hardware docs explicitly permit clobbering them.
- Override fields are easy to misuse: setting an override value without its enable bit may do nothing, while setting the enable bit with a stale value can force a PHY signal into an unsafe state.
- Interrupt status and clear registers are split into similarly named `*_IRQ`, `*_IRQ_CLR`, `IRQ_MASK`, and `IRQ_MASK_2` groups. Confusing status, clear, and mask bits could lose events or leave interrupts stuck.
- MPLLA/MPLLB groups are highly repetitive. Copy/paste errors can target the wrong PLL while still compiling because corresponding A/B field names often have identical bit layouts.
- CR2/CR3 and lane/supervisor namespaces are mixed in one line range. Consumers must not treat `RAWLANEX`, `SUP`, and `LANE0` fields as interchangeable.
- The line range starts and ends mid-register-definition, so local completeness checks for matching shift/mask pairs will report false positives unless neighboring chunks are included.
- Generated spelling is part of the API. Odd names such as `SHIFT_MASTER_LANE_ORVD_EN`, `RTUNE_OVRD_EN`, `MPLLAB`, `MPLL_FRACN_EN` versus `MPLLA_FRACN_EN`, or `NC*` fields should not be normalized casually because macro users may depend on exact tokens.

## Unresolved Cross-Chunk References

- Lines before 124985 contain the comment for `DPCSSYS_CR2_RAWLANEX_DIG_FSM_FAST_RX_CONT_AFE_CAL`; this chunk only includes its two shifts and two masks.
- The earlier CR2 raw-lane FSM fast-calibration sequence begins before this range with related `FAST_RX_CONT_*` registers, so the full calibration flow cannot be reconstructed from this chunk alone.
- Lines after 127385 complete `DPCSSYS_CR3_LANE0_DIG_TX_PWRCTL_TX_PSTATE_P1` with `TX_P1_ANA_DCC_COMP_CAL_EN`, reserved shift, all masks, and then continue into `P2` and TX power-up timing registers.
- Absolute register addresses, base indices, access methods, reset defaults, and read/write permissions are not present in this sh/mask slice. They require matching generated offset headers, register tables, driver code, or hardware documentation.
- Equivalent fields for other CR instances and other lanes are outside this chunk. This range cannot establish whether CR3 lane-0 settings are cloned, remapped, or uniquely wired relative to other lanes.
