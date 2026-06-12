# Chunk Research: chunk_1c5c0e279516_0059

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`, lines 141673-144141.

## Scope

This chunk is a generated C preprocessor register field map for AMD DCN 3.2.0 C20 PHY CR2 registers. It contains only `#define` constants for bit shifts and masks; there are no functions, types, runtime branches, storage declarations, or direct register I/O operations in this line range.

The covered register namespace starts in the middle of RAWLANE2 RX firmware/IRQ/control definitions, covers a large RAWLANE3 TX/RX PCS/FW/PMA/FSM run, and ends at the first mask of RAWLANEAON0 TX memory breakpoint 2. The chunk is bounded by split register blocks at both ends.

## APIs and Exposed Constants

The public surface is the macro API consumed by AMDGPU/DCN register helpers:

- `*_SHIFT` constants define bit positions within 16-bit PHY registers.
- `*_MASK` constants define the corresponding bit masks, usually using an `L` suffix.
- Register blocks are introduced by generated comments of the form `//C20_PHY_CR2_...`; the comments are not semantic C API but are important for human grouping.

Major macro groups visible here:

- RAWLANE2 RX firmware exchange tail: `C20_PHY_CR2_RAWLANE2_DIG_RX_FW_XF_TXMAIN_DIR`, `TXPOST_DIR`, `CLK_CTRL_0`, and `OUT_0`.
- RAWLANE2 RX IRQ/status/control/FSM: `RX_IRQ_CTL_*`, `RX_CTL_*`, `RX_PMA_XF_*`, and `DIG_FSM_*`.
- RAWLANE3 TX PCS interface and context configuration: `TX_PCS_XF_LANE_*`, `TX_PCS_XF_OVRD_IN_*`, `TX_PCS_XF_IN_*`, `TX_PCS_XF_OVRD_OUT_0`, `TX_PCS_XF_OUT_0`, and `TX_PCS_XF_CNTX_CFG_0..2`.
- RAWLANE3 TX firmware exchange, IRQ, control, and PMA interface: `TX_FW_XF_*`, `TX_IRQ_CTL_*`, `TX_CTL_*`, and `TX_PMA_XF_*`.
- RAWLANE3 RX PCS interface and context configuration: `RX_PCS_XF_OVRD_IN_0..4`, `RX_PCS_XF_IN_0..3`, `RX_PCS_XF_OUT_0`, and `RX_PCS_XF_CNTX_CFG_0..8`.
- RAWLANE3 RX firmware exchange, IRQ, control, PMA interface, and FSM: `RX_FW_XF_*`, `RX_IRQ_CTL_*`, `RX_CTL_*`, `RX_PMA_XF_*`, and `DIG_FSM_*`.
- RAWLANEAON0 TX beginning: `TX_FW_STATES_0`, `TX_FW_STATES_1`, and the start of `TX_MEM_BREAKPOINT_2`.

Representative field families include reset/request/ack handshakes, override enable/value pairs, power state and width/rate fields, loopback controls, PLL/MPLL state controls, RX/TX IRQ mask/enable/status/clear fields, margining controls, equalization and adaptation controls, PMA request/reset/ack interfaces, FSM jump/breakpoint/status/scratch registers, and skip/fast calibration toggles.

## Control Flow

There is no executable control flow in this chunk. The implicit control relationships are hardware protocol relationships encoded as fields:

- `RESET`, `REQ`, and `ACK` fields form PCS/FW/PMA handshake surfaces.
- `*_OVRD_VAL` plus `*_OVRD_EN` pairs describe override paths where software can force a value instead of the hardware/FSM source.
- `*_IRQ`, `*_IRQ_CLR`, `IRQ_MASK`, and `IRQ_EN_FLAGS` blocks describe interrupt lifecycle surfaces: mask or enable, observe event, then clear or acknowledge.
- FSM fields such as `FSM_JMP_ADDR`, `FSM_JMP_EN`, `FSM_CMD_START`, `FSM_OVRD_EN`, `FSM_STATUS_MON`, `FW_CFG_STAGE`, and `FW_SCRATCH_0..11` expose state-machine control/diagnostic surfaces but do not implement state transitions in this header.
- `FAST_*` and `SKIP_*` calibration fields alter the hardware FSM path for TX/RX startup, power-up, VCO, DCC, DFE, AFE, CTLE, VGA, ATT, margining, and related calibration/adaptation stages.

Any actual sequencing, polling, or register read/write ordering must be implemented by users of these macros outside this header.

## State

The state represented by this chunk is hardware register state, not C memory state. Field groups indicate several hardware state categories:

- Link/lane state: lane link number, power state, lane width/rate, data enable, invert, beacon, loopback, and transceiver mode.
- Clock and PLL state: TX/RX clock enables/selectors, MPLLA/MPLLB state, MPLL selection, VCO/ref load values, CDR SSC, divider enable, and CDR PPM limits.
- Calibration and adaptation state: DCC, DFE, IQ, CTLE, VGA, ATT, AFE, signal detect, phase adjust, margin IQ/VDAC, adaptation requests/progress/FOM, and calibration done bits.
- Interrupt state: reset/request/rate/pstate/adaptation/termination/margining events and their clear/acknowledge bits.
- FSM/debug state: jump address/bank, breakpoint addresses/enables, memory address monitor, status monitor flags, firmware config stage bits, and scratch registers.
- AON TX state at the end of the chunk: `RX_ERR_SLICER_STATE`, spare firmware state bits, and the beginning of a TX memory breakpoint register.

Most registers are 16-bit field layouts with reserved masks filling unused bits. Multi-bit fields use masks such as `0x0003L`, `0x00FFL`, `0x03FFL`, `0x0FFFL`, or `0xFFFFL`; single-bit fields use one-hot masks.

## Dependencies

Visible dependencies are structural rather than include-level:

- These macros depend on the generated naming convention shared by AMDGPU ASIC register headers: `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- They are useful only together with corresponding register address/offset definitions from the same DCN 3.2.0 ASIC register family. This chunk provides field layouts, not register addresses.
- Consumers are expected to use these masks and shifts through DCN/AMDGPU register read-modify-write helpers or generated field access macros elsewhere in the driver.
- RAWLANE2 and RAWLANE3 definitions are mechanically parallel. Code that abstracts per-lane access likely depends on the lane number embedded in the macro name, not on any runtime parameter visible here.

No local `#include`, `#ifdef`, `enum`, or function dependency is present in this line range.

## Risks

- Boundary split risk: the chunk begins with `C20_PHY_CR2_RAWLANE2_DIG_RX_FW_XF_TXMAIN_DIR` field macros but not its preceding comment block, and ends before the full `C20_PHY_CR2_RAWLANEAON0_DIG_TX_MEM_BREAKPOINT_2` block is complete.
- Manual edit risk: this is generated hardware definition data. Any hand change to a shift or mask can silently corrupt register programming.
- Reserved-bit risk: many registers define explicit `RESERVED_*` masks. Consumers must avoid setting reserved bits unless hardware documentation requires it.
- Lane-copy risk: RAWLANE2 and RAWLANE3 blocks are highly repetitive. A wrong lane prefix in consuming code could program a different physical lane while still compiling cleanly.
- Override risk: `*_OVRD_EN` fields can force handshake, state, PLL, adaptation, margining, or PMA signals. Misuse can desynchronize firmware/FSM/hardware state.
- Interrupt lifecycle risk: IRQ mask/enable/status/clear definitions are separate. Consumers must use the correct polarity and clear/ack register for each event; this header does not encode write-one-to-clear semantics or ordering.
- Calibration skip/fast risk: `FAST_*` and `SKIP_*` fields can bypass or shorten hardware calibration/adaptation phases. Incorrect use may cause unstable links, failed training, or marginal signal quality.

## Unresolved Cross-Chunk References

- The preceding chunk likely contains the comment and possibly related fields for `C20_PHY_CR2_RAWLANE2_DIG_RX_FW_XF_TXMAIN_DIR`, plus earlier RAWLANE2 RX firmware exchange definitions.
- The following chunk continues `C20_PHY_CR2_RAWLANEAON0_DIG_TX_MEM_BREAKPOINT_2` with `BREAKPOINT_EN_MASK` and reserved mask definitions, then proceeds into additional RAWLANEAON0 TX SRAM/recovery/control registers.
- Register address definitions corresponding to these field masks are outside this chunk and are needed to identify the actual MMIO offsets.
- Runtime users of these macros are outside this chunk; no call sites or sequencing rules are visible here.
