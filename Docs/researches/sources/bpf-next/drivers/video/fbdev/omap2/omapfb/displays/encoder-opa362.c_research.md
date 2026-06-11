# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/encoder-opa362.c

Source group: `group-003490-ef3d1f3e2c0c`
Grouped report: `Docs/researches/groups/group-003490-ef3d1f3e2c0c_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/encoder-opa362.c`
Purpose: bridge/output driver for a TI OPA362 analog video amplifier controlled by a GPIO.

Important symbols/configuration: `panel_drv_data` holds upstream ATV source and optional `enable_gpio`; `opa362_atv_ops` implement connect/disconnect/enable/disable/timing proxying; `opa362_set_type()` warns unless type is composite.

Dependencies/integration role: OF-only, registers an output via `omapdss_register_output()`, not a display. It sits between an upstream ATV source and a downstream connector/display in the DSS graph.

Risks: limited functionality by design; no timing defaults of its own; uses `WARN_ON` rather than hard failure for type mismatch.

Study notes: compare with `encoder-tfp410.c` and `encoder-tpd12s015.c` to see the DSS distinction between “output bridge” and “terminal connector”.
