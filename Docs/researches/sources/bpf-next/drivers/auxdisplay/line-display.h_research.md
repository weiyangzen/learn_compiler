# Research: sources/bpf-next/drivers/auxdisplay/line-display.h

Source group: `group-001052-3aebeba01aa9`
Grouped report: `Docs/researches/groups/group-001052-3aebeba01aa9_research.md`

## `sources/bpf-next/drivers/auxdisplay/line-display.h`
Purpose: public API for the line-display core. It defines mapping types, `struct linedisp_map`, `struct linedisp_ops`, `struct linedisp`, and the attach/register entry points.

Dependencies/integration: the header ties segment-mapping helpers (`map_to_7segment.h`, `map_to_14segment.h`) to a generic display abstraction used by several simple display drivers. Study notes: `linedisp->buf` is the current visible window, while `message` can be longer and is managed by the core.
