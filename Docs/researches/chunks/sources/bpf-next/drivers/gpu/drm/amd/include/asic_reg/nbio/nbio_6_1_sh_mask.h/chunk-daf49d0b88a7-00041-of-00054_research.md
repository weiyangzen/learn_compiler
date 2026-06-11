## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`

This chunk is a generated-style AMDGPU register bitfield mask/shift header for NBIO 6.1 DWC E12MP PHY X4 namespace registers. It contains only C preprocessor constants: `#define` symbols for bit shifts and masks, grouped by register comments. The visible region covers raw lanes 1, 2, and 3 plus shared `SUPX` PHY control/status registers.

Important symbol patterns:

- Per-register field constants use:
  - `...__FIELD__SHIFT`
  - `...__FIELD_MASK`
- Most registers appear 16-bit wide, with masks ending in `L`, for example `0xFFFFL`, `0x00FFL`, `0x0001L`.
- Repeated lane blocks include `RAWLANE1`, `RAWLANE2`, and `RAWLANE3`, with nearly identical definitions for PCS/PMA handshakes, FSM status, adaptation, IRQ, TX/RX control, and analog front-end offsets.
- Common single-bit status/control fields include `ACK`, `REQ`, `RESET`, `RX_ADAPT_DONE`, `INIT_PWRUP_DONE`, `LANE_CMNCAL_DONE`, interrupt clear bits, and override enable bits.
- Wider tuning fields include PLL multipliers/bandwidths, DFE tap values, CTLE/VGA adaptation values, RTUNE values, VCO load values, and timing thresholds.

The visible register groups include:

- `DIG_AON_*`: always-on lane analog/adaptation fields such as AFE offset, DFE phase/data/bypass/error offsets, RX phase adjustment, MPLL coarse tuning, RTUNE values, adaptation status, slicer control, and lane common calibration status.
- `DIG_IRQ_CTL_*`: RX reset/request/rate/pstate/adapt IRQ indicators, clear registers, and IRQ mask fields.
- `DIG_PCS_XF_*`: PCS transfer/interface override and observed inputs/outputs for TX/RX control, lane number, adaptation ACK/FOM, and TX pre/main/post direction.
- `DIG_PMA_XF_*`: PMA-side lane/supervisor/TX/RX override interfaces and ACK/status fields.
- `DIG_FSM_*`: lane FSM override, memory-address monitor, status monitor, and “fast” calibration/control shortcuts.
- `DIG_TX_CTL_*` and `DIG_RX_CTL_*`: TX/RX FSM enable/timing/clock/LOS/data-enable continuous status fields.
- `SUPX_DIG_*`: shared PHY/supervisor controls for ID code, refclk override, MPLLA/MPLLB overrides and ASIC inputs, level controls, analog PLL outputs, RTUNE, termination, analog status, and MPLL power/calibration state.

Dependencies are implicit: this header is meant to be included by AMDGPU kernel code that reads/writes memory-mapped hardware registers using register addresses defined elsewhere. This file supplies only masks and shifts, not addresses, functions, structs, enum types, or access helpers.

Integration role: these constants let driver code compose and extract register fields without hard-coded bit arithmetic. They are ABI/binary-tooling-relevant because incorrect bit positions can directly misprogram GPU PHY hardware, affecting link bring-up, PLL calibration, RX/TX state machines, interrupts, and lane adaptation.

Risks and cautions:

- The file is likely generated from hardware register specs; manual edits are high risk.
- Many lane blocks are mechanically repeated. Copy/paste drift between `RAWLANE1`, `RAWLANE2`, and `RAWLANE3` would be hard to spot but hardware-visible.
- Reserved masks are defined; write paths must avoid accidentally setting reserved bits unless the surrounding driver intentionally writes full register values.
- Several fields share similarly named concepts across PCS, PMA, AON, FSM, and SUPX scopes. Mixing constants from the wrong lane or block would compile cleanly but target the wrong bit layout.
- The chunk ends mid-definition for `...PCLK_EN_AND_VCO_CLK_STABILIZATION_TIME_THRESHOLD`, so this is not a complete view of the file.

Study notes: treat this as register-schema data, not algorithmic code. When reading users, first identify the register namespace and lane number, then pair the `__SHIFT` and `_MASK` constants for the same field. For modifications, prefer regenerating from the authoritative ASIC register database/spec rather than hand-editing individual macros.
