# Research: sources/bpf-next/drivers/auxdisplay/line-display.c

Source group: `group-001052-3aebeba01aa9`
Grouped report: `Docs/researches/groups/group-001052-3aebeba01aa9_research.md`

## `sources/bpf-next/drivers/auxdisplay/line-display.c`
Purpose: generic core for fixed-width line displays exported through sysfs rather than `/dev`, including message storage, scrolling via timer, optional 7-seg/14-seg mapping tables, and both direct attachment and child-device registration modes. Important symbols are `linedisp_display()`, `linedisp_scroll()`, sysfs attrs `message`, `num_chars`, `scroll_step_ms`, `map_seg7`, `map_seg14`, plus `linedisp_attach/detach/register/unregister`.

Dependencies/integration: backends provide `linedisp_ops->update` and optionally `get_map_type`; several auxdisplay drivers (`ht16k33`, `img-ascii-lcd`, `max6959`, `seg-led-gpio`) build on this. Risks/study notes: `update()` is documented as non-sleeping yet some backends defer actual I/O through workqueues; attachment tracking uses a global list keyed by `struct device *`, so lifecycle correctness matters.
