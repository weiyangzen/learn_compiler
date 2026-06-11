# Research: sources/bpf-next/drivers/media/mc/mc-entity.c

Source group: `group-002154-a0b836355ec5`
Grouped report: `Docs/researches/groups/group-002154-a0b836355ec5_research.md`

## `sources/bpf-next/drivers/media/mc/mc-entity.c`
Implements media graph object creation/destruction, pad initialization, graph walking, pipeline population/validation/start-stop, and link/interface management. Important symbols are `media_gobj_create/destroy`, `media_entity_pads_init`, DFS helpers for graph traversal, `media_pipeline_populate`, `__media_pipeline_start`, `media_create_pad_link(s)`, `__media_entity_setup_link`, and helpers for remote pad lookup and fwnode pad resolution. Integration role is the in-kernel graph engine used by entities, pipelines, and MC userspace ABI; risks are algorithmic complexity, heavy dependence on graph mutex discipline, backlink handling, and correctness of pad interdependency semantics. Study notes: separate three concerns while reading: object registry, graph traversal, and pipeline validation/link state changes.
