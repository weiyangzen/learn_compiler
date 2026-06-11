# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/dss-of.c

Source group: `group-003492-30035d011354`
Grouped report: `Docs/researches/groups/group-003492-30035d011354_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/dss-of.c`
- Purpose: small OF graph helper layer for DSS components.
- `dss_of_port_get_parent_device()` climbs from a port node toward a device node that has a `compatible` property, with a bounded search depth.
- `dss_of_port_get_port_number()` reads the port `reg` property and defaults to `0` on absence/error.
- `omapdss_of_find_source_for_first_ep()` finds endpoint `port 0`, resolves its remote port, and converts that to an `omap_dss_device` via `omap_dss_find_output_by_port_node()`. It returns `-EPROBE_DEFER` when the source output is not yet registered.
- Integration role: this file bridges graph-style DT topology to DSS output discovery without encoding panel/bridge specifics.
- Risks: helpers assume “first endpoint on port 0” semantics and fall back to `reg = 0`, which can hide malformed DT descriptions.
