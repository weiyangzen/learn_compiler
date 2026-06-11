# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-novatek-nt35510.c

Source group: `group-001762-d11109cc0523`
Grouped report: `Docs/researches/groups/group-001762-d11109cc0523_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-novatek-nt35510.c`
- Purpose: Highly configurable MIPI-DSI panel driver for displays built around the Novatek NT35510 controller.
- Important symbols: `nt35510_config` is the key artifact, documenting physical size, DSI mode flags, power-rail voltages, porch/scaler-like timing fields, gamma tables, and optional brightness/CABC control; `nt35510_send_long()` handles long vendor commands by sending a first DCS chunk then trailing generic writes.
- Configuration/integration: the driver supports at least `hydis,hva40wv1` and `frida,frd400b25025`, sets up two supplies (`vdd`, `vddi`), optional reset GPIO, and either external backlight or an internal DCS brightness backlight.
- Runtime flow: `prepare()` powers the panel, reads MTP IDs, switches manufacturer pages, programs page-1 power/gamma state and page-0 display state, exits sleep, optionally configures control-display/CABC, then turns the display on; `unprepare()` performs the reverse.
- Risks: correctness is extremely configuration-sensitive because almost every analog and timing parameter comes from `nt35510_config`; `nt35510_send_long()` assumes the controller accepts a DCS-start + generic-continuation pattern for long payloads, which is controller-specific behavior.
- Study notes: this is the most self-documenting file in the set because the config struct comments encode controller semantics that are hidden as raw tables in most other panel drivers.
