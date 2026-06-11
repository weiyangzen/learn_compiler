# Research: sources/bpf-next/drivers/media/test-drivers/vimc/vimc-streamer.h

Source group: `group-002235-833065531c28`
Grouped report: `Docs/researches/groups/group-002235-833065531c28_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vimc/vimc-streamer.h`
- Purpose: declares the `vimc_stream` object used by capture nodes and the streamer control entry point; `ved_pipeline[]` stores entities from capture side toward the ultimate source.
- Risks/study notes: `VIMC_STREAMER_PIPELINE_MAX_SIZE` bounds graph traversal and thread processing; the embedded `media_pipeline` object links this thread-level model with V4L2/media pipeline start/stop APIs in capture code.
