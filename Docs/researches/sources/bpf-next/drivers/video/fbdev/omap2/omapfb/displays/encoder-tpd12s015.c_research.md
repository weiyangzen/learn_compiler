# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/encoder-tpd12s015.c

Source group: `group-003490-ef3d1f3e2c0c`
Grouped report: `Docs/researches/groups/group-003490-ef3d1f3e2c0c_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/encoder-tpd12s015.c`
Purpose: HDMI bridge/protection chip driver for TPD12S015, handling charge-pump/HPD/level-shifter GPIO choreography around an upstream HDMI source.

Important symbols/configuration: three GPIOs model charge pump + HPD (`ct_cp_hpd_gpio`), level shifter enable (`ls_oe_gpio`), and hotplug detect (`hpd_gpio`); `tpd_read_edid()` only enables the level shifter during EDID reads when HPD is high; HDMI ops proxy timing/infoframe/HDMI-mode to upstream source.

Dependencies/integration role: OF-only, registers an HDMI output in the DSS graph via `omapdss_register_output()` and sits between an upstream HDMI source and connector.

Risks: GPIO acquisition uses unnamed index-based lookups, so DT ordering is ABI; no debounce or interrupt handling for HPD; assumes upstream HDMI ops exist and are valid.

Study notes: unlike the passive connector drivers, this one actively sequences board-level signal conditioning hardware.
