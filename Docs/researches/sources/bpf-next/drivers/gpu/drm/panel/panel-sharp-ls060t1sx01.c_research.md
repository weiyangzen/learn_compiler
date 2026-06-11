# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-sharp-ls060t1sx01.c

Source group: `group-001765-f4012022e965`
Grouped report: `Docs/researches/groups/group-001765-f4012022e965_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-sharp-ls060t1sx01.c`
- Purpose: generated DSI panel driver for Sharp LS060T1SX01, focused on careful multi-rail sequencing and a minimal vendor init for a 1080x1920 video-mode panel.
- Important symbols: `struct sharp_ls060` stores four named regulators (`vddi`, `vddh`, `avdd`, `avee`) plus reset GPIO; `sharp_ls060_on()` writes vendor command `0xbb`, starts memory write, exits sleep, and enables display.
- Control flow: `prepare()` enables rails in a strict order with inter-rail delays, resets the panel, and then runs the on sequence; failure unwinds power in reverse order and asserts reset high; `unprepare()` sends off/sleep, disables rails with matching delays, asserts reset, and drops the final supply.
- Dependencies/integration role: uses plain regulator getters rather than bulk APIs because ordering matters, obtains backlight through `drm_panel_of_backlight()`, and exposes `sharp,ls060t1sx01` as a 4-lane RGB888 DSI video-burst/no-EOT/non-continuous device.
- Risks/study notes: on/off helpers themselves return or ignore only aggregated DSI status, so identifying the exact failed command still requires tracing; the reset line’s active polarity is implicit in toggling `0/1/0` and later parking at `1`, so board wiring must match the vendor sequence exactly.
