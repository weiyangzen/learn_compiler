# Chunk Research: chunk_fa78ced2415f_0031

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`  
Line range: 71504-73886

## Scope And Role

This chunk is a generated AMDGPU DPCS 4.2.2 register field header section. It defines preprocessor constants for bit shifts and masks, not executable functions. The visible API is the macro namespace consumed by AMD display/link code when composing or decoding 16-bit DPCS register values.

The range starts in the middle of `DPCSSYS_CR3_LANE3_DIG_RX_STAT_STAT_CTL1`, covers the end of CR3 lane 3 RX statistic and TX analog fields, then a large CR3 raw common block, then most of CR3 raw lane 0 PCS/FSM/IRQ/PMA/TX/RX control masks, and finally the beginning of the equivalent CR3 raw lane 1 PCS/FSM definitions through `FAST_RX_DFE_ADAPT`.

## APIs And Visible Entry Points

The exported API surface consists of `#define` pairs named as:

- `DPCSSYS_CR3_*__FIELD__SHIFT`, the bit offset used before shifting field values into a register word.
- `DPCSSYS_CR3_*__FIELD_MASK`, the mask used to isolate or clear the field in a register word.
- Comment markers such as `//DPCSSYS_CR3_RAWLANE0_DIG_PCS_XF_TX_OVRD_IN`, which identify the hardware register whose fields follow.

Important register groups visible in this range include:

- CR3 lane 3 RX statistic controls and counters: `DIG_RX_STAT_STAT_CTL1`, `SMPL_CNT1`, `STAT_CNT_0` through `STAT_CNT_6`, `CAL_COMP_CLK_CTL`, `MATCH_CTL2` through `MATCH_CTL5`, `STAT_CTL2`, and `STAT_STOP`.
- CR3 lane 3 TX analog override/status registers: `DIG_ANA_TX_OVRD_OUT`, term-code override and clock override registers, TX EQ override registers, analog status, TX DCC DAC override controls, power/loopback/ATB measurement controls, DCC controls, miscellaneous TX controls, and reserved TX words.
- CR3 raw common registers: common control, MPLLA/MPLLB override inputs, bandwidth and SSC controls, lane FSM extension, MPLL state, TX calibration code, SRAM init, OCLA, supervisor analog override, PCS/FW ID codes, AON RTUNE values for lanes 0 through 7, AON SRAM/PG/supervisor/resistance/vref/reference-range/misc controls.
- CR3 raw lane 0 register families: PCS transmit and receive override/PCS input/output registers, adaptation and equalization controls, lane-number/reserved fields, ATE overrides, FSM override/status/fast-state flags, IRQ status/clear/mask registers, PMA transfer interface fields, TX and RX control fields, and additional ATE/master MPLL loop controls.
- CR3 raw lane 1 PCS/FSM subset: TX/RX override and PCS fields, ATE overrides, termination/equalization/phase-calibration fields, FSM override/status fields, and fast RX state bits through `DPCSSYS_CR3_RAWLANE1_DIG_FSM_FAST_RX_DFE_ADAPT`.

## Control Flow

There is no runtime control flow in this chunk. The file is a declarative hardware field map. Control flow appears only in downstream C code that includes this header and combines these constants with register access helpers.

The structural progression is sequential:

1. Complete the tail of lane 3 RX statistic control fields.
2. Define lane 3 analog TX override, status, calibration, measurement, and reserved fields.
3. Define CR3 raw common PLL, supervisor, identification, calibration, AON tuning, and power/reference fields.
4. Define the full raw lane 0 PCS/FSM/IRQ/PMA/TX/RX register-field surface.
5. Start the raw lane 1 mirror of the PCS/FSM surface and stop before later RAWLANE1 FSM, IRQ, PMA, TX, and RX control families.

## State And Data

All state represented here is hardware state encoded as bitfields. Most masks are 16-bit values with `L` suffixes, matching a register-field convention where each DPCS register is treated as a 16-bit word even though C constants are wider integer literals.

Notable state categories:

- Statistic state: sample counters, `STAT_CNT_*` enables, sample-done bits, match patterns and masks, counter stop, sample count disable, data-delay selection, and valid-loss/valid-control bits.
- TX analog state: TX clock/data/refgen/VCM/serial/reset enables, data-rate fields, RX detect control, termination code, driver source, EQ pull enable/direction, pre/post/EQ mux fields, loopback, ATB measurement muxes, DCC calibration range/control/selection/clock compensation, and miscellaneous resistor/current/reference selection controls.
- Common PLL and always-on state: MPLLA/MPLLB request/reset/power state, divide clock enable, calibration enables, SSC step/peak/downspread controls, MPLL state, TX calibration code, SRAM initialization, OCLA, supervisor overrides, ID/FW codes, per-lane RTUNE RX/TX up/down values, AON power gating, supervisor status, VREF stats, resistance override/ASIC values, and reference range.
- PCS transfer state for raw lanes: TX/RX request/reset/rate/width/PSTATE/LPD, override enable bits, handshake ACKs, PCS input/output mirrors, loopback enables, RX adaptation enables/requests, VCO/ref load values, TX coefficients, termination controls, lane number, ATE override value/enable pairs, and equalization values.
- FSM and IRQ state for raw lane 0 and initial raw lane 1: FSM jump/command/override/break controls, memory address/status monitors, fast state bits, lock/status flags, phase offset, RX/TX IRQ status and clear bits, interrupt masks, lane transceiver and loopback IRQs, DCC on-demand IRQ, and TX reset/request IRQs.

The raw lane 0 and raw lane 1 definitions intentionally duplicate many field layouts with only the lane number in the macro prefix changing. Consumers may use lane-specific register offsets from companion headers and these lane-specific mask names together.

## Dependencies

This chunk depends on the rest of the generated AMDGPU ASIC register header set:

- Companion address/offset headers provide the register addresses; this file only provides field shifts and masks.
- Earlier and later sections of `dpcs_4_2_2_sh_mask.h` provide adjacent register definitions for the same CR3 lane/common blocks and other DPCS instances.
- Downstream AMD display and link code must include this header directly or through generated ASIC register include aggregators, then use these macros with register read/modify/write helpers.

The generation convention is also a dependency: each register marker is followed by `_SHIFT` definitions and corresponding `_MASK` definitions. Tooling or code review should preserve that pairing and the exact generated names because callers commonly reference these macros by full register/field names.

## Risks And Edge Cases

- The chunk starts at line 71504 after the first six `DPCSSYS_CR3_LANE3_DIG_RX_STAT_STAT_CTL1__STAT_CNT_*_EN__SHIFT` definitions. A reader using only this chunk sees the masks for counters 0 through 6 but only the shift values for counter 6 onward.
- The chunk ends exactly after `DPCSSYS_CR3_RAWLANE1_DIG_FSM_FAST_RX_DFE_ADAPT`; the following RAWLANE1 fast-state, IRQ, PMA, TX, and RX control masks are outside this range.
- The macros are hardware contracts. Any manual edit to a shift or mask can silently corrupt register programming at runtime even though the header still compiles.
- Reserved fields are explicitly named and masked. Callers should avoid setting reserved bits unless hardware documentation or generated tables require preserving read values during read/modify/write.
- Many fields use paired `*_OVRD_VAL` and `*_OVRD_EN` bits. Setting a value bit without its corresponding enable may have no effect; setting an enable bit with stale value bits can force unintended hardware state.
- Several lane 0 and lane 1 families are mirror images. Copy/paste errors between lane prefixes are easy to miss because field names and masks are otherwise identical.
- Lowercase field fragments appear in analog lane 3 groups, for example `ovrd_clk_shift` and `dcc_dac_reg`, while most digital groups use uppercase field names. Case-sensitive references must match the generated macro exactly.
- The `L` suffix on masks relies on C integer literal rules. Code that stores masks in narrower signed types can truncate or sign-convert unexpectedly, although the visible masks are within 16 bits.

## Unresolved Cross-Chunk References

- The complete `DPCSSYS_CR3_LANE3_DIG_RX_STAT_STAT_CTL1` definition begins before line 71504 and is needed for the missing counter enable shift fields and its register marker.
- Earlier lane 3 RX statistic registers, including `MATCH_CTL1` and `STAT_CTL0`, are immediately before this chunk and provide context for the visible statistic counter and match-control fields.
- Register address macros for all names in this chunk are not present here; they should be found in the matching DPCS 4.2.2 offset/header files.
- Later chunks are needed for the remainder of `DPCSSYS_CR3_RAWLANE1_DIG_FSM_*`, RAWLANE1 IRQ controls, RAWLANE1 PMA transfer fields, and RAWLANE1 TX/RX control masks.
- The generated source data or scripts that produced `dpcs_4_2_2_sh_mask.h` are not visible in this chunk. If behavior must change, the generator or register database should be checked rather than editing only this header.
