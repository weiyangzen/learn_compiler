# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_streaming_to_mipi_types_hrt.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_streaming_to_mipi_types_hrt.h`
Defines convenience masks/LSB offsets for packing streaming-to-MIPI words, derived from `streaming_to_mipi_defs.h`. Important macros are `_HIVE_ISP_CH_ID_MASK`, `_HIVE_ISP_FMT_TYPE_MASK`, and the derived field LSBs. Integration is bitfield manipulation; risk lies entirely in correctness of the upstream width macros.
