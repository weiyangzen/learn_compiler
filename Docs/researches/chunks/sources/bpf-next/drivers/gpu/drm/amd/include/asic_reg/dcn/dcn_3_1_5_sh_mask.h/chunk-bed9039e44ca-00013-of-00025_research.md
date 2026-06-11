## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`

This chunk is a generated-style AMD DCN 3.1.5 ASIC register bitfield header. It defines `#define` constants for register field shifts and masks, using the recurring naming pattern:

`<INSTANCE>_<REGISTER>__<FIELD>__SHIFT` and `<INSTANCE>_<REGISTER>__<FIELD>_MASK`

The visible section covers display timing, output pixel/link control, hot-plug detect, DisplayPort, HDMI/TMDS, DSC, MST/MSO, secondary data packet, CRC/test, performance monitor, and memory power fields.

Important symbol groups:

- `OTG3_*`: Output Timing Generator 3 fields for static screen detection, 3D structure, GSL/vsync gap, master update lock, dynamic refresh rate timing, vupdate/vready/vstartup timing, clock control, DSC start position, pipe update status.
- `DWB_SOURCE_SELECT`, `GSL_SOURCE_SELECT`, `OPTC_CLOCK_CONTROL`, `ODM_MEM_*`: OPTC/misc display pipe routing, global sync source selection, display clock gating, ODM memory power control/status.
- `DC_PERFMON17_*`: performance monitor counter control/state/value fields, including interrupt enable/ack/status and counter selection.
- `HPD0_*` through `HPD4_*`: repeated hot-plug detect status/control/timer/fast-train/toggle-filter fields for five HPD instances.
- `DP0_*` and beginning of `DP1_*`: DisplayPort link, video stream, DPHY, CRC, fast training, secondary packet, MST slot allocation, MSA timing, DSC, metadata, ALPM, GSP packet, and double-buffer status fields.
- `DIG0_*`: digital frontend/backend, HDMI metadata/control/status/audio/ACR/VBI/infoframe/generic packet controls, TMDS test/control character/DC balance generation, FIFO status, and force-disable fields.

Dependencies are implicit rather than expressed with includes or code calls. These macros are meant to be consumed by AMDGPU display driver register access helpers that combine a register address definition with these masks/shifts to read, write, pack, or test hardware bitfields. The header itself has no functions, types, control flow, or runtime behavior.

Integration role: this file is ABI/binary-tooling relevant because these constants encode the hardware register layout. Any driver code using DCN 3.1.5 register programming relies on exact bit positions and masks. Repeated instance prefixes like `HPD0`/`HPD1`, `DP0`/`DP1`, and `DIG0` let shared driver logic target multiple display engines by choosing the right register namespace.

Risks:

- The chunk begins mid-token (`REEN_CONTROL__...`), so this is not a complete file view.
- Values must match hardware specs exactly; a one-bit error can silently program the wrong hardware field.
- Many status/ack/clear fields coexist in the same registers, so careless read-modify-write code using these masks could accidentally clear interrupts or latch state.
- Several masks use high bits such as `0x80000000L`; consumers should use unsigned-width-safe handling when combining or shifting.
- The generated repetition invites copy/paste drift, especially between `DP0`/`DP1`, `HPD0`-`HPD4`, and GSP packet groups.

Study notes: read these macros as a hardware register map, not application logic. For any field, pair the `__SHIFT` with the matching `_MASK`; the mask gives field width and the shift gives position. The address block comments are useful landmarks for subsystem boundaries: OTG/OPTC timing, DIO HPD, DIO DP, and DIO DIG/HDMI/TMDS.
