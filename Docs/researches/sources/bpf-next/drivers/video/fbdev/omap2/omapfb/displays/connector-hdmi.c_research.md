# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/connector-hdmi.c

Source group: `group-003490-ef3d1f3e2c0c`
Grouped report: `Docs/researches/groups/group-003490-ef3d1f3e2c0c_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/connector-hdmi.c`
Purpose: HDMI connector sink for DSS, optionally with a GPIO-based HPD detect path.

Important symbols/configuration: `hdmic_default_timings` are 640x480 HDMI-safe defaults; ops mostly forward to `in->ops.hdmi` for connect/enable/timings/EDID/infoframe/HDMI-mode; `hdmic_detect()` prefers `hpd_gpio` if present, else upstream detect.

Dependencies/integration role: OF-only driver that finds its upstream HDMI source in the DSS graph and registers a display object via `omapdss_register_display()`.

Risks: HPD GPIO is optional, so detection semantics vary by platform; the driver does not itself debounce HPD or manage interrupts.

Study notes: unlike the DVI connector, HDMI-specific control surfaces like AVI infoframes and HDMI-vs-DVI mode are part of the connector-visible API here.
