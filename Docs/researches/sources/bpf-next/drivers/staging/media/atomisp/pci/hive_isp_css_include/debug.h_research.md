# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/debug.h

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/debug.h`
Top-level debug API dispatcher defining storage-class macros and selecting public vs private inline implementation. It is the entry point for host/SP/ISP debug code; study note is that linkage and inlining behavior change materially with `__INLINE_DEBUG__`.
