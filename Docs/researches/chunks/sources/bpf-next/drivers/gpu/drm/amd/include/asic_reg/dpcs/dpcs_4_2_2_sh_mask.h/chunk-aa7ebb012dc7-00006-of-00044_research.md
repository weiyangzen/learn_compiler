## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`

This chunk is a generated-style AMDGPU register bitfield header for DPCS 4.2.2. It defines C preprocessor constants for register field shifts and masks, mostly for 16-bit register payloads represented in 32-bit constants with `L` suffixes. The visible scope covers the tail of `CR0_LANE2` RX analog fields, a large `CR0_LANE3` lane block, common raw DPCS controls, and the start of `RAWLANE0` PCS/PMA/FSM/IRQ fields.

Important symbol pattern:

- `DPCSSYS_<block>__<field>__SHIFT` gives the bit offset.
- `DPCSSYS_<block>__<field>_MASK` gives the already-shifted mask.
- Register blocks are introduced by comments such as `//DPCSSYS_CR0_LANE3_DIG_ASIC_TX_OVRD_IN_0`.
- Most fields occupy bits `0..15`; upper bits are commonly named `RESERVED_*` or `NC*`.

Major visible register groups:

- `CR0_LANE2_ANA_RX_*`: RX analog power, squelch, calibration, ATB measurement, and reserved fields.
- `CR0_LANE3_DIG_ASIC_*`: ASIC-facing TX/RX override inputs/outputs, actual ASIC inputs/outputs, lane loopback, request/ack, reset, data enable, pstate, rate, width, MPLL selection, RX detect, async controls, and clock sync.
- `CR0_LANE3_DIG_TX_PWRCTL_*`: TX power-state definitions for `P0`, `P0S`, `P1`, `P2`, power-up timing registers, DCC DAC control/address/data, and clock alignment.
- `CR0_LANE3_DIG_RX_STAT_*`: RX statistic/sample counters, pattern match controls, stat counter enables, validity/loss controls, and stop/start bits.
- `CR0_LANE3_DIG_ANA_*` and `CR0_LANE3_ANA_TX_*`: digital-to-analog TX override/status fields, TX EQ controls, termination code controls, DCC calibration controls, ATB measurement selections, loopback, power override, clock override, and miscellaneous analog knobs.
- `CR0_RAWCMN_DIG_*`: common PHY reset, MPLLA/MPLLB override controls, spread-spectrum clocking controls, init calibration disable, RTUNE request, HDMI mode override, MPLL state, firmware/PCS ID codes, SRAM init/bootloader config, power-gating overrides, supervisor overrides, VREF status, and common RTUNE values for indexed lanes `0..7`.
- `CR0_RAWLANE0_DIG_PCS_XF_*`: raw lane 0 PCS transmit/receive handshakes, overrides, pstate/rate/width, reset/req/ack, adaptation controls, RX EQ values, lane number, ATE overrides, and TX/RX termination controls.
- `CR0_RAWLANE0_DIG_FSM_*`: firmware/FSM override controls, status monitors, many `FAST_*` calibration/adaptation flags, lock bits, DCC flags/status, OCLA enables, and calibration status.
- `CR0_RAWLANE0_DIG_IRQ_CTL_*`: per-event IRQ bits, clear bits, and interrupt masks for RX/TX reset/request/rate/pstate/adaptation, lane mode, phase calibration, loopback, and DCC on-demand.
- `CR0_RAWLANE0_DIG_PMA_XF_*`: PMA-facing lane/supervisor/TX/RX override paths, MPLL enables, request/reset/data-enable overrides, RTUNE handshakes, MPHY PWM/async overrides, and RX adaptation phase-map override.

Dependencies are purely preprocessor-level: this chunk declares no functions, types, includes, or storage. Consumers are expected to combine these masks/shifts with MMIO register access helpers elsewhere in AMDGPU display/PHY code. The header’s integration role is ABI-adjacent hardware description: it lets driver code set or read precise PHY/DPCS fields without hard-coding bit positions at each use site.

Risks:

- The file is likely machine-generated; manual edits can silently desynchronize software from hardware register specifications.
- Many fields are override enables paired with override values. Setting a value without the corresponding `*_OVRD_EN` bit, or leaving an override enabled accidentally, can change PHY bring-up, link training, calibration, or power behavior.
- Reserved/NC masks are named but should not be treated as ordinary writable fields unless hardware documentation explicitly says so.
- The chunk begins mid-symbol and ends mid-register, so this is not a complete view of the header or even of the surrounding register group.
- Repeated structures across lanes and MPLLA/MPLLB make copy/paste mistakes easy, especially where similar fields have different bit positions or widths.

Study notes:

- Read each register comment as the grouping boundary; the macros immediately below it are the field map for that register.
- For writing fields, use `((value << SHIFT) & MASK)` style logic or existing AMD register-field helpers if available.
- Pay attention to field width from the mask, not only the shift. Examples include 1-bit flags, 2-bit `PSTATE`/`WIDTH`, 3-bit `RATE`, 6-bit cursor values, 10-bit termination values, and 15-bit counters.
- The `RAWCMN` blocks describe common shared PHY resources, while `RAWLANE0` and `LANE3` blocks describe per-lane datapath/control surfaces.
- This header is best treated as register metadata; behavioral meaning lives in the driver code that uses these constants and in the hardware spec, neither of which is visible in this chunk.
