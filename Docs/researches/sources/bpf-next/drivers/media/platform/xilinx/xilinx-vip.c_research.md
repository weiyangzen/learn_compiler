# Research: sources/bpf-next/drivers/media/platform/xilinx/xilinx-vip.c

Source group: `group-002227-230147aa7b5c`
Grouped report: `Docs/researches/groups/group-002227-230147aa7b5c_research.md`

## `sources/bpf-next/drivers/media/platform/xilinx/xilinx-vip.c`
- Purpose: shared utility implementation for Xilinx video IP blocks: format tables, DT-to-format mapping, register bit helpers, resource init/cleanup, and generic subdev pad enumeration helpers.
- Important symbols: `xvip_video_formats[]`, `xvip_get_format_by_code()`, `xvip_get_format_by_fourcc()`, `xvip_of_get_format()`, `xvip_set_format_size()`, `xvip_clr_or_set()`, `xvip_clr_and_set()`, `xvip_init_resources()`, `xvip_enum_mbus_code()`, `xvip_enum_frame_size()`.
- Integration/risk/study notes: all higher-level Xilinx drivers reuse this as their common hardware/format vocabulary. Risks: the format table is intentionally small, so unsupported DT combinations return `-EINVAL`; `xvip_init_resources()` enables the clock unconditionally and callers are responsible for cleanup.
