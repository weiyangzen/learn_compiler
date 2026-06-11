# Research: sources/bpf-next/drivers/media/test-drivers/vimc/vimc-streamer.c

Source group: `group-002235-833065531c28`
Grouped report: `Docs/researches/groups/group-002235-833065531c28_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vimc/vimc-streamer.c`
- Purpose: pipeline runner for VIMC, walking from a video node back to the source entity, enabling `s_stream`, spawning a kernel thread, and passing frames source-to-sink by chaining each entity’s `process_frame()` callback.
- Risks/study notes: pipeline discovery follows the first sink-pad connection returned by the media graph, so topology assumptions matter; the thread silently drops an iteration if a node returns `NULL`/`ERR_PTR`; pacing comes from the first sensor found in the pipeline, otherwise a fixed 30 fps default is used.
