# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_instance.h

Source group: `group-002197-8ce34f610bfd`
Grouped report: `Docs/researches/groups/group-002197-8ce34f610bfd_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_instance.h`
- Purpose: defines the per-session state object shared across V4L2, HFI, buffer, power, and control paths.
- Important symbols/config: default dimensions, source/capture format enums, `struct iris_fmt`, and `struct iris_inst` fields covering locks, formats, crop/compose rectangles, capabilities, buffer arrays, stream state, m2m context, timestamp metadata, codec, and encoder geometry.
- Dependencies/integration: includes buffer/core/utils headers, embeds `iris_buffers[BUF_TYPE_MAX]`, and is the anchor object used by both HFI generations.
- Risks/study notes: `iris_inst` is large and stateful; understanding buffer handling requires tracking `state`, `sub_state`, `fw_caps`, `buffers`, `tss`, and encoder-specific width/height fields together.
