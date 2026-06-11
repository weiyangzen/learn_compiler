# Research: sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_pipe.c

Source group: `group-002205-5f6a8d1c40e7`
Grouped report: `Docs/researches/groups/group-002205-5f6a8d1c40e7_research.md`

## `sources/bpf-next/drivers/media/platform/renesas/vsp1/vsp1_pipe.c`
Core VSP1 pipeline logic: it defines the master `vsp1_format_info` tables, format lookup/enumeration, colorspace normalization, pipeline state transitions, frame-end handling, alpha propagation to UDS, and the backward partition-walk algorithm used for sliced processing. Integration is through `vsp1_pipeline`/`vsp1_entity`/DLM/WPF/RPF helpers; main risks are state/lock ordering around stop/run, the entity-list ordering contract for partitioning, and a visible index-arithmetic hazard in `vsp1_get_format_info_by_index()` if HSIT formats are exposed without the Gen2-only table layout it assumes.
