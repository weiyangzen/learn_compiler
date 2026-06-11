## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_2_0_sh_mask.h`

Partial view of a generated AMD DCN 4.2 register shift/mask header. This chunk defines C preprocessor constants for bitfield positions (`__SHIFT`) and masks (`_MASK`) used to pack, update, and decode memory-mapped display hardware registers. It contains no functions or types, only ABI-relevant register layout constants.

Important symbol groups visible:

- `CM3_CM_GAMCOR_RAMB_REGION_*`: gamma correction RAM-B exponential-region LUT offsets and segment counts for region pairs 4-33. Each pair uses low/high halves of a 32-bit register, with LUT offsets masked by `0x000001FF` / `0x01FF0000` and segment counts by `0x00007000` / `0x70000000`.
- `CM3_CM_*`: color-management controls for HDR multiplier, memory power control/status, dealpha, coefficient format, test debug index/data, histogram configuration, histogram lock/index/data/status, and histogram interrupt control.
- `DC_PERFMON13_*`: display performance monitor counter controls, state, interrupt/status, and counter value registers. These expose event selection, counter state selection, run/stop modes, interrupt enable/ack/status, and 64-bit-ish counter value access split across low/high fields.
- `DP_AUX0_*` through `DP_AUX4_*`: repeated DisplayPort AUX channel control blocks. Each instance defines enable/reset, software transaction control, arbitration, interrupts, SW/LS status, data index/data fields, DPHY TX/RX timing controls, DPHY status, and AUX PHY wake control/status.
- `HPD0_*` through `HPD4_*`: hot-plug-detect status/control blocks, including HPD sense/status, interrupt ack/enable/polarity, RX interrupt handling, connection/RX timers, fast-train delays, and toggle filter delays.
- `DPIA_MUX0_*` through `DPIA_MUX5_*`: DisplayPort-over-USB4/adapter mux control-style fields, including enable/reset status, encoder type select, DIG DP source select, and HPO DP source select.
- `PHY_MUX0_*` through `PHY_MUX4_*`: PHY mux encoder selection and port type fields.
- `DCOH_TOP_*`: top-level DCOH clock gate disable bits, DCN active status, and spare register mask.
- `FMT0_*` and `FMT1_*`: output formatter clamp, dynamic expansion, pixel encoding/subsampling, bit-depth truncation/dithering, random seed/offset, clamp control, side-by-side stereo width, 4:2:0 memory power, and 4:2:2 edge control fields.
- `DPG0_*` and start of `DPG1_*`: display pattern generator control, ramp, dimensions, color, offset/segment, and status masks.
- `OPPBUF0_*`, `OPP_PIPE0_*`, `OPP_PIPE_CRC0_*`: output pixel processor buffer controls, pipe clock/bypass controls, and pipe CRC configuration/results.

Dependencies are implicit: users must combine these constants with the matching register address definitions from companion ASIC register headers and with AMD DRM register access helpers/macros elsewhere. This file supplies only field geometry, not register addresses or access logic.

Integration role is low-level hardware ABI description. Any driver code programming DCN 4.2 display blocks relies on these masks/shifts to avoid hard-coded bit operations when configuring AUX transactions, HPD interrupts, formatter output, pattern generation, performance counters, histogram collection, and output pipe CRC.

Risks:

- The chunk begins mid-definition and ends mid-symbol, so this is not a complete file view.
- These constants are hardware-contract data; incorrect masks or shifts can silently program the wrong bitfields.
- Repeated instance blocks (`DP_AUX0`-`4`, `HPD0`-`4`, `FMT0`/`FMT1`) are structurally similar, which helps consistency but makes copy/generation errors hard to spot by inspection.
- Some fields intentionally alias the same bit, such as `AUX_SW_USE_AUX_REG_REQ` and `AUX_SW_PENDING_USE_AUX_REG_REQ`; consumers must know whether a bit is command-like, status-like, or both.
- Several masks use full-width or high-bit values with `L` suffix, so signedness and type width matter if reused outside normal kernel-style unsigned register helpers.

Study notes: read this file as a machine-generated register schema, not hand-written logic. The naming convention is `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`; the mask already includes the shifted bit position. For programming a field, callers generally shift the field value by `__SHIFT` and constrain/update using `_MASK`. Repeated blocks reveal the hardware topology visible in this chunk: multiple AUX/HPD lanes, multiple DPIA/PHY muxes, and per-pipe formatter/pattern/CRC/output-buffer resources.
