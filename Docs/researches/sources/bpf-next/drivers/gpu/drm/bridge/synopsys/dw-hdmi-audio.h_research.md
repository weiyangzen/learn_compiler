# Research: sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-hdmi-audio.h

Source group: `group-001619-5123573a3aed`
Grouped report: `Docs/researches/groups/group-001619-5123573a3aed_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-hdmi-audio.h`
Purpose: shared small interface header for DW HDMI audio helper drivers.

Important symbols/configuration:
- `struct dw_hdmi_audio_data`: shared AHB/GP audio handoff from DW HDMI core, carrying MMIO base, physical address, IRQ, HDMI pointer, ELD callback.
- `struct dw_hdmi_i2s_audio_data`: I2S-specific handoff with abstracted register read/write callbacks and ELD callback.

Dependencies/integration:
- Consumed by `dw-hdmi-ahb-audio.c`, `dw-hdmi-gp-audio.c`, and `dw-hdmi-i2s-audio.c`.
- Lets transport-specific audio drivers stay separate from the main DW HDMI core implementation.

Risks:
- Pure ABI-style header; field layout changes would affect multiple modules.

Study notes:
- The AHB/GP paths receive direct MMIO base/IRQ, while I2S receives generic read/write function pointers instead.
