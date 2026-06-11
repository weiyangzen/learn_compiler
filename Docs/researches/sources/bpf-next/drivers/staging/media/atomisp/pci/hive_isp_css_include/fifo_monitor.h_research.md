# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/fifo_monitor.h

Source group: `group-003324-0b28a77076c5`
Grouped report: `Docs/researches/groups/group-003324-0b28a77076c5_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_include/fifo_monitor.h`
Wrapper header for FIFO monitor APIs. Important pieces are `fifo_monitor_local.h`, `STORAGE_CLASS_FIFO_MONITOR_H/C`, and the `__INLINE_FIFO_MONITOR__` split between public and private forms. Integration is purely compile-time dispatch; any register map or state layout lives elsewhere.
