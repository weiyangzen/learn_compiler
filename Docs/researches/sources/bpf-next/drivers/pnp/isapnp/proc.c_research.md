# Research: sources/bpf-next/drivers/pnp/isapnp/proc.c

Source group: `group-003098-0dba151fa47d`
Grouped report: `Docs/researches/groups/group-003098-0dba151fa47d_research.md`

## `sources/bpf-next/drivers/pnp/isapnp/proc.c`
Purpose: procfs exposure of raw ISA PnP configuration bytes per logical device. Important symbols: `isapnp_proc_bus_read()` reading 256 bytes through `isapnp_read_byte()` within `isapnp_cfg_begin/end()`, and directory layout under `/proc/bus/isapnp/<card>/<dev>`. Dependencies/integration: only built with `CONFIG_PROC_FS` and attached after device enumeration. Risks/study notes: this is raw hardware inspection, not a stable abstract interface; concurrent reads still touch live configuration state.
