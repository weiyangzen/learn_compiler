## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`

This chunk is the tail of a generated offset header for DCN 3.0.2 AMD display/audio hardware. It contains only `#define` constants, mapping Azalia/HD-audio endpoint register names to per-endpoint indirect offsets. No logic is present; its purpose is ABI-stable naming for low-level register programming.

Important symbol groups visible here:
- `ixAZF0ENDPOINT{1..7}_...`: output audio endpoint register offsets.
- `ixAZF0INPUTENDPOINT{0..7}_...`: input audio endpoint register offsets.
- Repeated output families include converter setup (`...CONVERTER_FORMAT`, `...CHANNEL_STREAM_ID`, `...DIGITAL_CONVERTER`), capability discovery (`...AUDIO_WIDGET_CAPABILITIES`, `...STREAM_FORMATS`, `...SUPPORTED_SIZE_RATES`), sink/EDID-like data (`...AUDIO_DESCRIPTOR0..13`, `...SINK_INFO0..8`), transport/status (`...LPIB*`, `...DIGITAL_OUTPUT_STATUS`, `...FORMAT_CHANGED`), hotplug/interrupt plumbing (`...HOT_PLUG_CONTROL`, `...UNSOLICITED_RESPONSE*`, `...AUDIO_*_INT_STATUS`), and HDMI/DP channel-status overrides (`...CODEC_CS_OVERRIDE_0..8`).
- Input endpoints expose a smaller schema: converter controls, pin capabilities, pin sense/widget control, multichannel/HBR, channel allocation, hotplug/config-default, LPIB snapshotting, input status, and infoframe state.

Dependencies and integration role:
- These macros are meant to be included by AMD DRM display/audio driver code that performs indexed MMIO or register-window access.
- They likely pair with separate mask/shift headers and register access helpers elsewhere in the tree; this file only supplies numeric offsets.
- Every `addressBlock` declares `base address: 0x0`, so differentiation is entirely in the symbolic prefix and the surrounding access path chosen by the caller.

Risks and maintenance notes:
- The file is highly repetitive and appears machine-generated; manual edits are error-prone, especially cross-endpoint copy/paste drift.
- Because offsets repeat across endpoint namespaces, using the wrong endpoint prefix would silently target the wrong hardware block.
- This chunk starts mid-definition for `AZF0ENDPOINT1`, so any review of endpoint1 completeness must consult the earlier chunk.
- The output and input endpoint register sets are similar but not identical; code must not assume feature parity across both families.

Study notes:
- Treat this as a register catalog, not behavior documentation.
- The naming hierarchy is meaningful: `ENDPOINT` vs `INPUTENDPOINT`, `CONVERTER` vs `PIN`, then `PARAMETER`/`CONTROL`/`STATUS`.
- Repeated offsets across endpoints suggest common per-link hardware instances, with the software selecting an instance by namespace plus outer register-routing logic.
