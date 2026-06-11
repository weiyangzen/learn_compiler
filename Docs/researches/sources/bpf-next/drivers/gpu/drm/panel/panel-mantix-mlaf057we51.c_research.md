# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-mantix-mlaf057we51.c

Source group: `group-001762-d11109cc0523`
Grouped report: `Docs/researches/groups/group-001762-d11109cc0523_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-mantix-mlaf057we51.c`
- Purpose: MIPI-DSI panel driver for Mantix MLAF057WE51-X and a YS-branded compatible with slightly different timings.
- Important symbols: `mantix_init_sequence()` is a short generic-write vendor sequence; `default_mode_mantix` and `default_mode_ys` are selected directly from OF match data.
- Configuration/integration: uses three regulators (`"avdd"`, `"avee"`, `"vddi"`), `"reset"` and `"mantix,tp-rstn"` GPIOs, 4-lane RGB888 DSI with video, LPM, burst, and sync-pulse flags; bus format is exposed as RGB888 1x24.
- Runtime flow: `prepare()` powers rails in a specific order with FT8006P timing comments, deasserts both reset lines, and waits; `enable()` sends the vendor sequence, exits sleep, then sets display on; `disable()` / `unprepare()` send off/sleep and reverse the power sequence.
- Risks: the init sequence is undocumented and tiny relative to many other controllers, so a lot of behavior is implicit; `default_mode` comes from match data and is used without a fallback.
- Study notes: this driver is a clean example of separating electrical power sequencing in `prepare()` from logical panel programming in `enable()`.
