# Research: sources/bpf-next/drivers/gpu/drm/bridge/sii902x.c

Source group: `group-001618-4fdd5158356c`
Grouped report: `Docs/researches/groups/group-001618-4fdd5158356c_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/sii902x.c`
- Purpose: DRM bridge driver for Silicon Image SII902x RGB-to-HDMI transmitters, including connector detection/EDID, optional downstream bridge chaining, and HDMI audio via `hdmi-codec`.
- Important symbols/config: `struct sii902x` combines the I2C `regmap`, DRM bridge/connector, reset GPIO, an I2C mux used for DDC pass-through, input `bus_width`, a shared mutex, and an audio sub-structure with `mclk` and I2S lane mapping. `sii902x_regmap_config` disables regmap locking because the driver serializes access itself.
- Core control flow: `sii902x_init()` resets the chip, validates chip ID `0xb0`, enables HPD IRQ if available, initializes audio, creates a one-channel I2C mux, and registers the bridge. Mode programming in `sii902x_bridge_mode_set()` writes timing bytes and an AVI infoframe. Connector EDID reads go through the mux adapter with the same mutex held.
- Dependencies: I2C/SMBus, regmap, regulators, GPIO, DRM bridge/connector/EDID helpers, I2C mux core, and `sound/hdmi-codec.h` for the audio side.
- Integration role: Can operate as a full HDMI bridge with its own DRM connector, or as a pure bridge when `DRM_BRIDGE_ATTACH_NO_CONNECTOR` is used. `port@1` may supply an already-existing downstream bridge; otherwise this driver terminates the video pipeline itself.
- Risks: The DDC bypass path is delicate by design: comments explicitly forbid regmap use there because the parent adapter lock is held. `sii902x_bridge_atomic_get_input_bus_fmts()` allocates `input_fmts` and returns `NULL` on unsupported `bus_width` without freeing it. Audio/video share the same mutex because multi-register I2C sequences must stay atomic.
- Study notes: Key areas are the DDC bus acquisition/release logic, the split between bridge ops and connector ops, and the audio programming sequence (`sii902x_audio_hw_params()`), which programs I2S mapping, IEC status, and HDMI audio infoframes.
