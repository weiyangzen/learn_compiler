# Chunk Research: chunk_876eb0e28018_0032

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 76038-78502

## Scope

This chunk is a generated-style AMD DCN 3.2.0 register shift/mask header slice for C20 PHY CR0 raw lane 3 and raw-lane always-on calibration state. It contains preprocessor constants and register-name comments only. There are no C functions, structs, variables, branches, loops, conditional compilation blocks, or runtime statements in this range.

The range starts in the middle of `C20_PHY_CR0_RAWLANE3_DIG_TX_PCS_XF_OVRD_IN_2`, with only the trailing mask constants visible, then covers complete groups for RAWLANE3 digital TX, RX, firmware transfer, IRQ, control, PMA, and FSM registers plus RAWLANEAON0 digital TX/RX calibration and algorithm registers. It ends at the first shift constant of `C20_PHY_CR0_RAWLANEAON0_DIG_RX_DCC_DATA_DIFF_CODE`; the matching remaining shift/mask constants are outside this chunk.

## APIs And Data Defined

The public API surface is 2,097 visible `#define` constants across 369 visible register names. Macro names encode register, field, and value kind:

- `...__FIELD__SHIFT` constants provide bit positions for packing or extracting register fields.
- `...__FIELD_MASK` constants provide hexadecimal bit masks, almost all as 16-bit `L`-suffixed values such as `0x0001L`, `0x00FFL`, `0xFF00L`, or `0xFFFFL`.
- Register comments of the form `//C20_PHY_CR0_...` delimit the logical register whose field constants immediately follow.

Major groups in this chunk:

- RAWLANE3 TX PCS and firmware transfer registers: `DIG_TX_PCS_XF_*` and `DIG_TX_FW_XF_*` define reset/request/ack handshakes, P-state, low-power detect, data enable, invert, clock-ready, beacon, MPLL enable/state, deskew, recalibration, context select, rate/width/context configuration, VREG/VBOOST/IBOOST, KR driver enable, DCC control range, term control, and lane-number fields.
- RAWLANE3 TX interrupt and control registers: `DIG_TX_IRQ_CTL_*` exposes reset return requests, interrupt masks, enable flags, status flags, and clear bits for TX rate/reset/request, RX-to-TX parallel loopback enable/disable, RTUNE, TX term control, and lane transceiver mode. `DIG_TX_CTL_*` exposes FSM policy bits, RX-detect allowances, TX lane IRQ enables, clock controls, off-canvas continuous status, term code, firmware power-up done, and MPLLA/MPLLB restore calibration control.
- RAWLANE3 TX PMA transfer registers: `DIG_TX_PMA_XF_*` defines lane/supervisor override inputs and outputs, lane MPLLA/MPLLB input/output override values and enables, PHY-ready and restore-calibration flags, RTUNE request/done/status, recal flags, and supervisor input state such as PLL-ready and calibration-done indicators.
- RAWLANE3 RX PCS and firmware transfer registers: `DIG_RX_PCS_XF_*` and `DIG_RX_FW_XF_*` define reset/request/ack, P-state/LPD, rate/width, PLL selection/enables, adapt request/in-progress, EQ/DFE settings, CDR/VCO config, term/DCC controls, context configuration, calibration restart, TX pre/main/post direction controls, FOM, adapt ack, CDR clock enables, and firmware output status.
- RAWLANE3 RX interrupt and control registers: `DIG_RX_IRQ_CTL_*` exposes masks/enables/status/clear bits for reset/request/rate/P-state/adapt request/adapt disable, term control, margining IQ/VDAC/error-clear/init/finish/global events. `DIG_RX_CTL_*` exposes term code, continuous off-canvas/adapt status, adapt mode and selection, PPM drift, CDR detect status, PMA misc controls, FOMs, reference error snapshots, IQ left/right adjustment, phase-adjust linear/map values, margin delta/status/error, FSM IRQ enables, rate IRQ ack, IQ code read/write paths, and phase-update enable.
- RAWLANE3 RX PMA and FSM registers: `DIG_RX_PMA_XF_*` defines RX PMA override/input bits for PMA request/done and restore calibration. `DIG_FSM_*` defines FSM override command controls, jump-bank controls, breakpoints, memory address/status monitors, firmware stage/scratch registers, CR lock bits, fast-path flags, skip-calibration/adaptation knobs, and RX calibration status.
- RAWLANEAON0 TX state and calibration registers: `DIG_TX_FW_STATES_*`, SRAM recording, startup/continuous algorithm controls, fast flags, high-power protection, lane transceiver mode, power-up done, TX override input, MPLLA/MPLLB DCC calibration banks 0-3, calibration-done banks, live calibration-done flags, DCC code/range/diff/common-mode fields, calibration bank select, and TX input status.
- RAWLANEAON0 RX algorithm and calibration registers: startup calibration/adaptation algorithm skip controls, continuous algorithm controls, fast flags, VGEN/sigdet/AFE/reference/DFE offset registers, VDAC range, IQ calibration bounds/reset/adjust, RX DCC full/half data/bypass/phase bank values for banks 0-3, IQ calibration banks, calibration-done banks, live calibration bank select, and live DCC range/data/bypass/phase code registers.

## Control Flow

There is no executable control flow in this header range. The only structure is textual: register comments introduce groups, followed by paired `_SHIFT` and `_MASK` defines for each hardware field.

The implied external flow is in AMD DCN PHY/display code that includes this `_sh_mask` header with companion offset/address headers. Runtime consumers select or address the relevant C20 PHY register, read or construct a register value, then use these constants to mask, shift, set, clear, poll, or decode fields. This chunk does not show the register accessor helpers, indirect addressing sequence, lock ordering, polling loops, interrupt service routines, or calibration state machine code that consume these definitions.

## State And Data Effects

This chunk allocates no software storage and directly changes no software or hardware state. It describes hardware-visible state that other code may access:

- Link and lane state: reset/request/ack handshakes, P-state, low-power detect, lane number, rate, width, context select, lane transceiver mode, and TX/RX enable/readiness flags.
- Clocking and PLL state: MPLLA/MPLLB selection, enable, master-state bits, PLL-ready flags, TX clock enable, CDR/VCO configuration, divider/clock enable controls, and deskew enables.
- Calibration and adaptation state: TX/RX DCC control/data/bypass/phase values, full/half-rate calibration banks, IQ calibration values, calibration-done flags, calibration bank selection, startup/rate/continuous calibration skip bits, fast-path controls, adapt request/ack/in-progress, FOMs, and EQ/DFE/AFE offset values.
- Interrupt state: TX and RX interrupt masks, enable flags, status flags, clear bits, and rate IRQ acks for link events, adaptation events, margining events, RTUNE, term control, lane mode, and calibration completion.
- Debug/FSM state: FSM override/jump controls, breakpoints, monitored addresses/status, firmware configuration stage, scratch registers, CR locks, command-ready/ALU/wait status, SRAM recording controls, and RX calibration status.

All actual side effects depend on runtime code writing registers described by these constants. Because many fields are control, clear, override, or skip bits, incorrect use by consumers can materially alter PHY bring-up, link training, calibration, margining, interrupt delivery, or debug behavior even though this header itself is inert.

## Dependencies

This chunk depends on generated consistency across the AMD DCN 3.2.0 ASIC register headers:

- The companion offset/address definitions for DCN 3.2.0 C20 PHY registers are outside this `_sh_mask` slice. This file supplies only field shifts and masks, not register addresses or indirect indices.
- AMD DC/DM register helper macros are expected to combine address constants from offset headers with these `_SHIFT`/`_MASK` constants.
- Hardware/firmware contracts define the meaning of fields such as `PSTATE`, `REQ`, `ACK`, `MPLL_EN`, `DCC_CTRL_RANGE`, `ADAPT_REQ`, `FOM`, `RTUNE`, `FSM_CMD_START`, and calibration bank values.
- The repeated banked schemas depend on consistent numbering across banks 0-3 and across MPLLA/MPLLB, full/half-rate, data/bypass/phase, and common/differential values.
- The RAWLANE3 and RAWLANEAON0 prefixes imply this chunk is one lane/slice of a larger repeated PHY register set; peer lanes and neighboring AON sections are outside this range.

No local includes, typedefs, inline helpers, or generated metadata are visible in this chunk.

## Risks And Invariants

- The chunk starts mid-register. Lines 76038-76049 are only the trailing masks for `C20_PHY_CR0_RAWLANE3_DIG_TX_PCS_XF_OVRD_IN_2`; the register comment and matching shift definitions are before the chunk.
- The chunk ends mid-register. Line 78502 only defines `C20_PHY_CR0_RAWLANEAON0_DIG_RX_DCC_DATA_DIFF_CODE__HALF_RATE__SHIFT`; the full-rate shift and both masks continue after the chunk.
- Shift/mask pairs must remain bit-accurate. A wrong literal still compiles but can cause silent register corruption or failed PHY calibration/link training.
- Many fields are one-bit override enables paired with override values. Consumers must set value and enable bits coherently; setting only one half of a pair can leave hardware under automatic control or force stale/manual state.
- IRQ status and clear registers have near-identical names with `_IRQ` and `_IRQ_CLR` suffixes. A consumer typo can read a status instead of clearing it, or clear an event unintentionally.
- Calibration skip and fast-path fields intentionally bypass normal training/calibration work. Misuse can create fragile links that pass simple bring-up but fail under rate changes, margining, temperature drift, or PLL recalibration.
- Banked DCC/IQ calibration registers for banks 0-3 are highly repetitive. Generation or manual copy errors in bank numbers, MPLLA/MPLLB selectors, or full/half-rate fields would be difficult to detect at compile time.
- `RESERVED_*` masks are present for many registers. Runtime code should preserve reserved bits when updating adjacent fields unless hardware documentation explicitly permits writing them.
- The `L` suffix makes the constants C long literals. Consumers should treat them as unsigned hardware bit patterns, especially when masks cover high bits in registers outside this exact slice or when values are widened into 32-bit MMIO operations.

## Unresolved Cross-Chunk References

- Previous chunk context is needed for the complete `C20_PHY_CR0_RAWLANE3_DIG_TX_PCS_XF_OVRD_IN_2` definition, including its comment and all shift constants.
- Later chunk context is needed for the remainder of `C20_PHY_CR0_RAWLANEAON0_DIG_RX_DCC_DATA_DIFF_CODE` and subsequent RX DCC common-mode/bypass/phase code definitions.
- The matching DCN 3.2.0 offset/address header is needed to map these fields to actual MMIO or indirect register addresses.
- Runtime users are outside this chunk, so register access ordering, locking, polling timeouts, interrupt dispatch, firmware handshakes, lane replication, and hardware workaround logic remain unresolved.
