# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/encoder-tfp410.c

Source group: `group-003490-ef3d1f3e2c0c`
Grouped report: `Docs/researches/groups/group-003490-ef3d1f3e2c0c_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/displays/encoder-tfp410.c`
Purpose: DSS output bridge for the TFP410 DPI-to-DVI encoder.

Important symbols/configuration: `tfp410_dvi_ops` proxy connect/enable/timing flows to upstream DPI source; `pd_gpio` controls powerdown, active high; `tfp410_fix_timings()` forces polarity/edge settings expected by the chip.

Dependencies/integration role: OF-only, finds upstream DPI source via DSS graph, registers an output (`omapdss_register_output()`), and exposes DVI-style ops to downstream consumers.

Risks: `data_lines` exists in state but is never populated in visible code, so panel/DT-based lane width configuration is incomplete here; timing fields are silently rewritten by `tfp410_fix_timings()`.

Study notes: this is a classic bridge-driver pattern: normalize timings to hardware constraints, then proxy transport enablement.
