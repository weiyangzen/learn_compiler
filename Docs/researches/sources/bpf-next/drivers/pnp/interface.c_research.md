# Research: sources/bpf-next/drivers/pnp/interface.c

Source group: `group-003098-0dba151fa47d`
Grouped report: `Docs/researches/groups/group-003098-0dba151fa47d_research.md`

## `sources/bpf-next/drivers/pnp/interface.c`
Purpose: sysfs-style user interface for viewing and editing PnP device resources and options. Important symbols: the `resources`, `options`, and `id` attributes; `resources_store()` command parser supporting `disable`, `activate`, `auto`, `fill`, `get`, and `set io/mem/irq/dma/bus`; and formatting helpers for each resource type. Dependencies/integration: uses `pnp_res_mutex`, the generic add/init/auto-config helpers, and protocol `get()` when the user writes `get`. Risks/study notes: the write parser is deliberately loose and string-based, so malformed input tends to be partially interpreted rather than strongly rejected.
