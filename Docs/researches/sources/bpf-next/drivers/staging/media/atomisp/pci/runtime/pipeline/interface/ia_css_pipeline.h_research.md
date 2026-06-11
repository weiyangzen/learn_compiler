# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/pipeline/interface/ia_css_pipeline.h

Source group: `group-003328-5404741a7950`
Grouped report: `Docs/researches/groups/group-003328-5404741a7950_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/runtime/pipeline/interface/ia_css_pipeline.h`
- Public pipeline abstraction for chaining ISP binaries and/or firmware stages on SP/ISP threads.
- Core structs: `ia_css_pipeline_stage`, `ia_css_pipeline`, and `ia_css_pipeline_stage_desc`. API covers lifecycle, stage creation/finalization, stage lookup, stop/start, param-usage/mapping queries, and thread-map inspection.
- Integration note: the interface ties together frames, binaries, firmware handles, SP thread mapping, and IO-status sharing.
