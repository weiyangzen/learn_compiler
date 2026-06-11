# Research: sources/bpf-next/drivers/gpu/drm/bridge/analogix/analogix-anx6345.c

Source group: `group-001613-80a06ad0f601`
Grouped report: `Docs/researches/groups/group-001613-80a06ad0f601_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/analogix/analogix-anx6345.c`
- Purpose: DRM bridge driver for the Analogix ANX6345 eDP transmitter, handling power rails/reset, AUX channel, DPCD/EDID access, link training, and optional panel integration.
- Important symbols: `struct anx6345`; dual-regmap model over two I2C slave addresses; `anx6345_aux_transfer()`, `anx6345_dp_link_training()`, `anx6345_tx_initialization()`, `anx6345_start()`, connector `get_modes()`, and bridge enable/disable/attach hooks.
- Dependencies: regulators, reset GPIO, dummy I2C devices/regmaps, DRM DP AUX/EDID/panel/bridge APIs, and Analogix I2C helper headers.
- Integration role: presents the chip as a bridge with its own connector and DP AUX-backed EDID path, optionally forwarding to a panel.
- Risks: power sequencing has error paths that can leave one regulator enabled if the second enable fails; mode validation is coarse (`clock <= 154000`, no interlace); start/link-training failures power the device back down immediately.
- Study notes: the driver caches EDID under `lock` and powers the chip on only transiently for EDID if needed; it currently hardcodes 6 bpc input/output assumptions.
