# Research: sources/bpf-next/drivers/bus/omap-ocp2scp.c

Source group: `group-001079-cd48924e997c`
Grouped report: `Docs/researches/groups/group-001079-cd48924e997c_research.md`

## `sources/bpf-next/drivers/bus/omap-ocp2scp.c`
- Purpose: tiny bridge driver that populates child devices behind an OMAP OCP-to-SCP bus and, on most compatibles, patches the `OCP2SCP_TIMING` register so read-path timing is sane.
- Important symbols: `omap_ocp2scp_probe()`, `omap_ocp2scp_remove()`, `OCP2SCP_TIMING`, `SYNC2_MASK`, and the OF match table for `"ti,omap-ocp2scp"` / `"ti,am437x-ocp2scp"`.
- Dependencies/integration: uses DT child population, runtime PM, and one MMIO resource. `"ti,am437x-ocp2scp"` is special-cased to skip the timing rewrite.
- Risks/study notes: `pm_runtime_get_sync()` return is ignored; error paths depopulate children but do not attempt finer-grained rollback of any partial child probe side effects; functionality is otherwise intentionally narrow.
