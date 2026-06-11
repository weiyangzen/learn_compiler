# Research: sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6e8aa5x01-ams561ra01.c

Source group: `group-001765-f4012022e965`
Grouped report: `Docs/researches/groups/group-001765-f4012022e965_research.md`

## `sources/bpf-next/drivers/gpu/drm/panel/panel-samsung-s6e8aa5x01-ams561ra01.c`
- Purpose: dedicated DRM/MIPI-DSI panel driver for Samsung AMS561RA01 using the S6E8AA5X01 controller, with a fixed 720x1480@60 mode and panel-specific power, reset, init, and brightness programming.
- Important symbols: `MCS_*` command IDs model the panel vendor command set; `s6e8aa5x01_ams561ra01_cmds[]` is the core brightness LUT, pairing 34-byte gamma payloads and 3-byte AID payloads across many luminance steps; `struct s6e8aa5x01_ams561ra01_ctx` carries DRM panel, DSI, backlight, GPIO, and regulator state.
- Control flow: `prepare()` enables `vdd`/`vci` and performs a reset pulse sequence; `enable()` exits sleep, unlocks vendor access, pushes fixed controller setup (`PENTILE`, `PCD`, `ERRFLAG`, `DISPCTL`, long `LTPSCTL` payload), relocks, then turns display on; `disable()` and `unprepare()` reverse that sequence.
- Backlight integration: `s6e8aa5x01_ams561ra01_update_status()` treats the backlight brightness as a direct index into the LUT, writes gamma and AID blobs, then triggers `MCS_GAMMAUPD`; probe sets `brightness`/`max_brightness` to `ARRAY_SIZE(cmds) - 1`, so LUT size and backlight range must stay aligned.
- Dependencies/integration role: uses DRM panel helpers, `mipi_dsi_multi_context` batched-write helpers, regulator bulk APIs, optional reset GPIO, and a standalone backlight device; DT binding is `samsung,s6e8aa5x01-ams561ra01`.
- Risks/study notes: no explicit bounds check beyond backlight properties, so accidental brightness/property drift would index past the LUT; error handling is aggregated via `accum_err`, which is simple but makes the first failing command opaque; the long hard-coded command tables are the main maintenance surface and likely come from panel vendor tuning rather than discoverable protocol logic.
