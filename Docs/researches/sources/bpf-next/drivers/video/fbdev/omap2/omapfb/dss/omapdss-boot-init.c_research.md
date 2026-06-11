# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/omapdss-boot-init.c

Source group: `group-003493-1bac1f0559f2`
Grouped report: `Docs/researches/groups/group-003493-1bac1f0559f2_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/omapdss-boot-init.c`
- Purpose: early boot DT compatibility rewriting for panel/encoder nodes reachable from DSS graph, prefixing `compatible` strings with `omapdss,`.
- Important symbols: `omapdss_boot_init()` (`subsys_initcall`), graph walk `omapdss_walk_device()`, compat rewrite helpers `omapdss_omapify_node()` and `omapdss_update_prop()`.
- Dependencies: OF graph APIs, property update APIs, init-only allocation helpers, global linked-list traversal.
- Integration role: compatibility shim so omapdss-specific panel/encoder drivers can bind to generic-looking DT nodes without changing DT data format permanently.
- Risks: mutates live OF properties at boot; only rewrites non-root graph-reachable nodes; compatibility detection only checks first string for existing prefix.
- Study notes: the traversal tracks visited nodes to avoid cycles and preserves root DSS/output nodes while rewriting downstream endpoints.
