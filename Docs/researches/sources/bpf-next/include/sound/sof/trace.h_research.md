# Research: sources/bpf-next/include/sound/sof/trace.h

Source group: `group-003853-8615cd2f7b3d`
Grouped report: `Docs/researches/groups/group-003853-8615cd2f7b3d_research.md`

## `sources/bpf-next/include/sound/sof/trace.h`
Purpose: SOF trace DMA, runtime trace-filter, and panic-info ABI. Important symbols are deprecated/new trace DMA config structs, filter element/update structs, panic magic/code macros, and `sof_ipc_panic_info`; depends on SOF base and stream headers. Study note: both old and extended trace DMA formats are present, so callers must choose by ABI level and not assume a single trace payload format.
