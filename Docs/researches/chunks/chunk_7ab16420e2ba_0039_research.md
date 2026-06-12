# Chunk Research: chunk_7ab16420e2ba_0039

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`  
Line range: 90566-92943

## Scope

This chunk is a generated AMD DPCS 4.2.0 register shift/mask header slice. It contains preprocessor constants only; there are no C functions, structs, branches, loops, allocations, or direct MMIO operations in the chunk itself.

The exported constants describe bit positions and masks for `DPCSSYS_CR4` DisplayPort/PHY control/status registers. The line window begins at the final reserved mask for `DPCSSYS_CR4_LANE3_DIG_ASIC_LANE_ASIC_IN`, then covers the rest of the lane 3 digital/analog TX-oriented field definitions, the RAW common control block, most of RAW lane 0 PCS/FSM/IRQ/PMA/TX/RX control field definitions, and the beginning of RAW lane 1 PCS TX field definitions. The chunk ends mid-register after `DPCSSYS_CR4_RAWLANE1_DIG_PCS_XF_TX_PCS_IN__MPLLB_SEL__SHIFT`; the remaining shifts and masks for that register continue in the next chunk.

## APIs and Exported Constants

The "API" provided here is the generated macro contract used by AMD display register helpers:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for packing or extracting a field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for preserving, clearing, or testing the field in a 16-bit-style DPCS register value carried in a 32-bit C constant.

This chunk contains 2,122 `#define` lines. Major exported groups are:

- `DPCSSYS_CR4_LANE3_DIG_ASIC_*`: lane 3 ASIC-facing TX/RX inputs, outputs, and overrides. Fields include TX clock-ready, reset, invert, data enable, request, low-power detect, power state, rate, width, MPLL-B selection, detect-RX request, disable, main/pre/post cursor controls, beacon enable, async TX controls, TX ack, detect-RX result, RX ack/valid/adaptation status, and lane loopback masks.
- `DPCSSYS_CR4_LANE3_DIG_TX_PWRCTL_*`: lane 3 TX power-state programming for `P0`, `P0S`, `P1`, and `P2`; TX power-up timing registers; and DCC DAC control/address/range/selection/ack fields.
- `DPCSSYS_CR4_LANE3_DIG_TX_CLK_ALIGN_*` and `DPCSSYS_CR4_LANE3_DIG_TX_LBERT_CTL`: TX clock alignment and LBERT/test controls.
- `DPCSSYS_CR4_LANE3_DIG_RX_STAT_*`: RX statistics, match controls, sample counts, statistic counters, compare clock control, and statistic stop fields.
- `DPCSSYS_CR4_LANE3_DIG_ANA_*` and `DPCSSYS_CR4_LANE3_ANA_TX_*`: digital-to-analog TX override/status fields, TX termination code overrides, equalization overrides, DCC DAC override fields, analog TX override measurement/power/clock/misc/reserved fields, alternate bus fields, ATB controls, DCC controls, and termination code controls.
- `DPCSSYS_CR4_RAWCMN_DIG_*`: RAW common DPCS controls for MPLL-A/MPLL-B override inputs, bandwidth and SSC controls, lane FSM extension, common control, MPLL state control, TX calibration code, SRAM init done, OCLA, supervisor analog override, raw PCS/FW ID codes, AON common RTUNE values for RX/TXDN/TXUP banks 0-7, SRAM bitline config, power-gate/supervisor/resistor/reference-range overrides, VREF status, and miscellaneous config.
- `DPCSSYS_CR4_RAWLANE0_DIG_PCS_XF_*`: RAW lane 0 PCS transfer controls for TX/RX override inputs, PCS inputs/outputs, adaptation request/ack/FOM, TX pre/main/post direction, lane number, ATE override controls, RX EQ/phase calibration, TX/RX termination controls, and extra ATE-specific override registers.
- `DPCSSYS_CR4_RAWLANE0_DIG_FSM_*`: lane 0 FSM override/status/fast-sequence fields for RX startup/adaptation/calibration, TX common mode and RX detect, continuous calibration/adaptation, flags, CR lock, TX DCC flags/status, OCLA, TX EQ update, common calibration status, and RX IQ phase offset.
- `DPCSSYS_CR4_RAWLANE0_DIG_IRQ_CTL_*`: lane 0 interrupt request/status/clear/mask fields for RX reset/request/rate/pstate/adaptation, lane transceiver mode, RX PH2 calibration, RX2TX serial loopback, DCC on-demand, TX reset, and TX request.
- `DPCSSYS_CR4_RAWLANE0_DIG_PMA_XF_*`: PMA transfer controls for lane, supervisor, TX, RX, RTUNE, MPHY, and RX adaptation override paths.
- `DPCSSYS_CR4_RAWLANE0_DIG_TX_CTL_*` and `DPCSSYS_CR4_RAWLANE0_DIG_RX_CTL_*`: lane 0 TX/RX control FSM timing, clock, DCC continuous status, LOS masking, data-enable override, offcan/adaptation continuous status, and OCLA fields.
- `DPCSSYS_CR4_RAWLANE1_DIG_PCS_XF_TX_*`: start of RAW lane 1 PCS TX override input and PCS input definitions, mirroring the lane 0 field layout for TX state/rate/width/MPLL controls and ATE-style overrides.

## Control Flow

There is no direct runtime control flow in this chunk. The constants become control-flow inputs when included by AMDGPU display code and passed through register helper macros that compose read-modify-write operations, status polls, or interrupt clears.

The practical runtime flow is indirect:

1. `dpcs_4_2_0_sh_mask.h` provides bitfield metadata.
2. A consumer includes the generated header; repository search shows `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c` includes this exact header.
3. Register address headers, such as the related DPCS offset headers, identify the MMIO/indexed register addresses.
4. Display link/PHY resource code can combine offset constants with these shift/mask constants to program lane power state, clocking, MPLL, DCC, equalization, loopback, RX adaptation, PMA/PCS overrides, and interrupt/status behavior.

Because the file contains only macro definitions, sequencing requirements are not encoded here. Correct sequencing must be enforced by the runtime DPCS/PHY/link-training code that uses the constants.

## State

This chunk describes hardware state and control fields, not software-owned state.

Important hardware state categories visible in the line range include:

- Lane 3 TX datapath input state: clock-ready, reset, invert, data-enable, request, power state, link rate, lane width, MPLL selection, detect-RX request, disable, beacon, cursor, async data, and loopback selection.
- Lane 3 TX power state and timing: analog reference generator, VCM hold, analog and word clocks, analog reset, serial enable, digital clock enable, data enable, RX detect allowance, DCC compensation calibration, per-state `P0/P0S/P1/P2` controls, and multiple power-up timing registers.
- Lane 3 DCC and analog TX state: DCC CR bank address/data, DAC range/selection/address/ack, TX termination code, equalization overrides, ATB controls, analog power overrides, and analog status bits.
- Lane 3 RX/statistical observation state: load values, data masks, match controls, sample counts, statistic counters, compare-clock control, and stop controls.
- RAW common state: MPLL-A/MPLL-B overrides, SSC controls, common lane FSM extension, MPLL state control, SRAM initialization status, calibration code, AON RTUNE values, power-gate and supervisor overrides, resistor/VREF/reference range status and controls.
- RAW lane 0 PCS/FSM/PMA state: TX/RX PCS inputs and outputs, override enables and override values, adaptation controls, RX equalization controls, PH2 calibration, termination controls, fast FSM phase markers, IRQ latches/clears/masks, PMA transfer controls, TX/RX FSM controls, LOS/data-enable overrides, and continuous calibration/adaptation status.
- RAW lane 1 TX PCS state: initial TX override and TX PCS input controls for reset, request, power state, low-power detect, width, rate, MPLL selection, and related override values.

Many fields follow an `*_OVRD_VAL` plus `*_OVRD_EN` pattern. That pattern indicates a hardware override value paired with an enable bit; consumers must update both fields coherently to avoid leaving stale override values active or writing values that are ignored because the enable bit remains clear.

## Dependencies

The chunk depends on the generated AMD DPCS register model. Its field constants must remain consistent with:

- DPCS offset/address headers for the same register block. Repository search shows related addresses in files such as `dpcs_4_2_3_offset.h`; this chunk itself supplies masks and shifts only.
- Runtime AMDGPU display code that includes `dpcs_4_2_0_sh_mask.h`; in this tree, `display/dc/resource/dcn31/dcn31_resource.c` includes the exact header.
- AMD display register helper conventions, where `_SHIFT` and `_MASK` constants are consumed by macros and field tables for MMIO/indexed register updates.
- Hardware documentation or generated register databases for the DPCS CR4 PHY/common/lane blocks. These constants are effectively ABI data between the driver and the display PHY hardware.

The register naming also encodes structural dependencies:

- Lane 3 ASIC/TX/ANA groups are instance-specific and should line up with lane 3 offset definitions.
- RAW common groups are shared across raw lanes and MPLL/common calibration state.
- RAW lane 0 and RAW lane 1 groups should retain matching bit layouts where the hardware repeats a per-lane register family.

## Risks

- A wrong mask or shift can silently program the wrong hardware bit. In this chunk that can affect link training, PHY power sequencing, TX equalization, RX adaptation, loopback/test mode, MPLL selection, interrupt handling, or analog calibration.
- The file is highly repetitive and generated. Copy-generation drift is a practical risk, especially across lane 0/lane 1 mirrored register groups and across repeated RTUNE banks 0-7.
- Override pairs are easy to misuse. Setting an `*_OVRD_VAL` field without the matching `*_OVRD_EN`, or clearing an enable while leaving a value stale, can produce behavior that is difficult to diagnose from software traces.
- Status, clear, and mask fields share similar names in the IRQ groups. Confusing an IRQ status register with a clear register or mask register could drop events, leave interrupts asserted, or mask required link/PHY events.
- Power-state fields combine analog clocks, reset, serial enable, data enable, RX detect allowance, and DCC calibration. Incorrect use can race powered-down analog blocks or prevent link bring-up.
- The chunk starts and ends mid-register family, so local validation cannot prove complete definitions for `DPCSSYS_CR4_LANE3_DIG_ASIC_LANE_ASIC_IN` or `DPCSSYS_CR4_RAWLANE1_DIG_PCS_XF_TX_PCS_IN`.
- Most masks use 16-bit ranges in 32-bit C constants. Consumers must preserve reserved bits and avoid assuming full 32-bit field width.

## Unresolved Cross-Chunk References

- Lines before 90566 contain the comment and active loopback field shifts/masks for `DPCSSYS_CR4_LANE3_DIG_ASIC_LANE_ASIC_IN`; this chunk begins only at its `RESERVED_15_2_MASK`.
- The next chunk is needed for the rest of `DPCSSYS_CR4_RAWLANE1_DIG_PCS_XF_TX_PCS_IN`, including additional shifts after `MPLLB_SEL` and all masks for that register.
- Later RAW lane 1 PCS/PMA/FSM/IRQ/TX/RX control definitions are not visible in this chunk and likely continue after line 92943.
- Address offsets, register block bases, and any per-lane register tables are outside this shift/mask chunk. The merged per-file research should cross-reference the matching offset headers and runtime code that maps DPCS lanes to display link/PHY instances.
- This chunk does not show whether generated DPCS 4.2.0 field layouts are intentionally reused with 4.2.3 offset headers or whether there are ASIC-specific deltas elsewhere; that requires cross-file comparison.
