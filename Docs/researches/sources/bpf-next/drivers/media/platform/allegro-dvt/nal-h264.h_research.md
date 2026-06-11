# Research: sources/bpf-next/drivers/media/platform/allegro-dvt/nal-h264.h

Source group: `group-002178-e6c32a8b4adf`
Grouped report: `Docs/researches/groups/group-002178-e6c32a8b4adf_research.md`

## `sources/bpf-next/drivers/media/platform/allegro-dvt/nal-h264.h`
- Defines C representations for H.264 SPS/PPS/VUI/HRD syntax and inline mappers from V4L2 enums to H.264 numeric fields.
- Important helpers are `nal_h264_profile()`, `nal_h264_level()`, and the colorimetry/quantization mapping functions used by `allegro-core.c` when generating SPS.
- Integration role: shared schema between the codec-specific NAL generator/parser and the Allegro encoder driver.
- Study note: the structs mirror spec syntax quite directly, including nested unions/anonymous structs for mutually exclusive syntax branches.
