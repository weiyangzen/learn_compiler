## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for DPCS 4.2.2. It contains only preprocessor constants: `*_SHIFT` and `*_MASK` definitions for 16-bit hardware registers, mostly under `DPCSSYS_CR0_RAWLANE3_*` and `DPCSSYS_CR0_RAWAONLANE{0,1,2}_*`. The visible range starts mid-definition and ends mid-definition, so this is a partial view.

Important symbol groups:

- `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_*`: PCS crossbar TX/RX override, input, output, adaptation, termination, lane number, ATE, and loopback control fields.
- `DPCSSYS_CR0_RAWLANE3_DIG_FSM_*`: finite-state-machine override, monitor, fast calibration/adaptation flags, lock bits, OCLA controls, DCC status, common calibration status.
- `DPCSSYS_CR0_RAWLANE3_DIG_IRQ_CTL_*`: interrupt status, clear, and mask bits for RX/TX reset/request/rate/pstate/adapt, lane transceiver mode, phase calibration, loopback, and DCC on-demand events.
- `DPCSSYS_CR0_RAWLANE3_DIG_PMA_XF_*`: PMA-side lane, SUP, TX/RX, MPHY, RTUNE, and adaptation override fields.
- `DPCSSYS_CR0_RAWAONLANE{0,1,2}_DIG_*`: always-on lane telemetry/control fields repeated per lane, including AFE/DFE offset values, RX adaptation values, fast flags, MPLL disable/status, signal detect calibration, firmware config, TX DCC bank access, and lane transceiver mode.

Dependencies are implicit rather than expressed in this chunk. The header has no includes, functions, structs, or types visible; it is meant to be consumed by AMDGPU display/PHY register access code that combines these masks and shifts with register addresses from sibling `*_offset.h` or similar generated ASIC register headers. The `L` suffix on masks makes them long integer constants, which matters for C preprocessor arithmetic and register macros.

Integration role: this file is ABI/hardware-interface relevant. Driver code likely uses these constants to read-modify-write specific DPCS/PMA/PCS bits without hardcoding numeric positions. Correctness depends on exact agreement with the ASIC register specification; these constants form part of the low-level contract between the kernel driver and GPU display PHY hardware.

Risks:

- Incorrect masks or shifts can silently program the wrong hardware bits, affecting link training, power state transitions, PLL state, interrupts, calibration, loopback, or signal detection.
- Many registers are 16-bit logical fields represented as wider C constants; callers must preserve reserved bits during writes.
- The repeated lane blocks are mechanically similar but lane-specific. Copy/paste or generation errors between `RAWAONLANE0`, `1`, and `2` would be hard to detect by review alone.
- Override-enable fields are paired with override-value fields throughout the chunk; setting values without the matching enable bit may have no effect, while setting enable bits accidentally can bypass normal PHY/FSM behavior.

Study notes: read this file as data, not logic. The naming pattern is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`; field width is derivable from the mask. For example, `RATE_MASK 0x000000E0L` with shift `0x5` is a 3-bit field, while single-bit control flags use masks like `0x00000001L`. The visible chunk centers on raw lane 3 control/status and always-on lane calibration telemetry for lanes 0-2, so it is most relevant when tracing display link bring-up, RX/TX adaptation, fast calibration shortcuts, IRQ handling, and PHY override/debug paths.
