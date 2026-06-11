# Research: sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-hdmi-i2s-audio.c

Source group: `group-001619-5123573a3aed`
Grouped report: `Docs/researches/groups/group-001619-5123573a3aed_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-hdmi-i2s-audio.c`
Purpose: `hdmi-codec` integration for the DW HDMI I2S audio input block.

Important symbols/configuration:
- Inline `hdmi_write()` / `hdmi_read()` forward to callback-based accessors from `dw_hdmi_i2s_audio_data`.
- `dw_hdmi_i2s_hw_params()`:
  - rejects clock-provider mode,
  - resets audio FIFOs,
  - selects active I2S lanes based on channel count,
  - configures sample width and I2S/Right-J/Left-J/DSP format,
  - programs sample rate, channel status/count/allocation in DW HDMI core.
- `dw_hdmi_i2s_audio_startup()` / `shutdown()` directly toggle HDMI audio path.
- `dw_hdmi_i2s_get_dai_id()` expects HDMI audio endpoint on OF graph port 2.
- Probe registers an `hdmi-codec` platform device via `platform_device_register_full()`.

Dependencies/integration:
- Uses `dw-hdmi.h` register definitions plus DW HDMI exported helpers.
- Fits into ASoC via `hdmi-codec`, with DAI identification driven by OF graph endpoint parsing.

Risks:
- Format support is limited to explicit `hdmi-codec` enums; unsupported combinations fail early.
- `fmt->bit_clk_provider | fmt->frame_clk_provider` uses bitwise OR in a boolean test; correct enough here, but noteworthy style.
- OF expectation “port 2” is hard-coded and platform-sensitive.

Study notes:
- This is the cleanest audio wrapper in the subset: most work is parameter translation into DW HDMI registers.
- It differs from GP audio mainly in explicit low-level I2S lane/register programming.
