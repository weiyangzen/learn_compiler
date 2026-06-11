# Research: sources/bpf-next/arch/sparc/prom/tree_64.c

Source group: `group-000896-9303d1489d89`
Grouped report: `Docs/researches/groups/group-000896-9303d1489d89_research.md`

## `sources/bpf-next/arch/sparc/prom/tree_64.c`
Purpose: sparc64 IEEE-1275 device-tree/property API. Important symbols: `prom_node_to_node`, `prom_getchild/parent/sibling`, property helpers, `prom_firstprop/nextprop`, `prom_finddevice`, `prom_node_has_property`, `prom_setprop`, `prom_inst2pkg`, `prom_ihandle2path`. Dependencies/integration: every operation marshals an argument array and uses `p1275_cmd_direct`; `CONFIG_SUN_LDOMS` redirects `prom_setprop` to `ldom_set_var` in guests. Risks/study notes: property walking is straightforward but entirely firmware-driven; no explicit locking here because `p1275_cmd_direct` already serializes entry.
