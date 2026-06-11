## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_2_sh_mask.h`

This chunk is a hardware register bitfield header for AMD DCN 3.1.2 display blocks. It contains only preprocessor `#define`s for register field shifts and masks; there are no functions, structs, includes, or executable logic visible. The file is ABI-relevant in the hardware sense: these constants encode the software contract for programming GPU display registers.

Important visible macro families:

- `DIG4_*`: HDMI/DIG backend fields for generic packet controls, guard control, double-buffer control, ACR audio clock regeneration, AFMT enable, backend enable/source/mode/HPD selection, TMDS control/sync/pattern/DC-balancer fields, and force-disable.
- `AFMT0_*` through `AFMT4_*`: repeated Audio Formatter register fields per DIG instance. These cover HDMI audio packet rate/layout/channel enable, DP audio stream ID, HDMI audio infoframe fields, IEC 60958 channel-status fields, audio CRC/test/ramp controls, status/overflow/change acknowledgements, audio source selection, and memory power state.
- `DME0_*` through `DME4_*`: metadata engine control and memory power fields, including HUBP requestor ID, engine enable, stream type, double-buffer pending/taken/clear/disable, missed-transmission status/clear, and low-power memory controls.
- `VPG0_*` through `VPG4_*`: video packet generator fields for generic packet indexed access/data bytes, frame/immediate update bits and pending bits for generic packets 0-14, generic lock/conflict status, memory power, ISRC indexed data, and MPEG infoframe bytes/update.
- `DP_AUX0_*`: DisplayPort AUX controller fields for control/reset/HPD selection/test/deglitch, software transaction control/status/data, link-service status/data, arbitration, interrupts, DPHY TX/RX timing/status, and GTC sync control/error/status.

Dependencies are implicit: code using this header must combine these `_SHIFT` and `_MASK` constants with register addresses and MMIO read/write helpers defined elsewhere. The visible naming convention is systematic: `BLOCK_REGISTER__FIELD__SHIFT` and `BLOCK_REGISTER__FIELD_MASK`.

Integration role: this header lets AMD DRM display code manipulate individual hardware fields without hard-coded bit arithmetic at call sites. The repeated AFMT/DME/VPG definitions suggest per-display-pipe instances 0-4 with mostly identical layouts, while `DIG4` and `DP_AUX0` expose specific backend/AUX instance fields.

Risks and cautions:

- This is generated-looking hardware data; small numeric mistakes can produce silent display/audio/DP AUX failures.
- Many repeated instance blocks are nearly identical, so copy/paste or generator drift is a real review risk.
- Some fields intentionally alias the same shift/mask, e.g. `AUX_SW_USE_AUX_REG_REQ` and `AUX_SW_PENDING_USE_AUX_REG_REQ`; consumers must understand read/write semantics from hardware docs or surrounding code.
- Mask names such as `AUX_SW_DONE_MASK_MASK` are awkward but likely reflect a hardware field named `*_MASK`.
- High-bit masks use `L` literals such as `0x80000000L`; consumers should avoid signedness surprises when combining with narrower or signed integer types.
- The provided chunk starts and ends mid-file, including a truncated final `#define`; do not treat this excerpt as a complete compilable header.

Study notes: read this as a register map, not as normal C logic. The useful approach is to group by hardware block and instance, then trace where a given macro family is consumed by register access helpers. Pay special attention to pending/taken/ack/clear fields, because those usually encode hardware handshakes rather than simple configuration bits.
