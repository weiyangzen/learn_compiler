# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/fifo_monitor_global.h

Source group: `group-003323-80bebf2fdb21`
Grouped report: `Docs/researches/groups/group-003323-80bebf2fdb21_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/hive_isp_css_common/fifo_monitor_global.h`
Defines the stream-switch selector values and documents a historical naming mismatch between “SP” and “ISP” routing. Integration is through FIFO monitor state code and GP-device switch registers; the main risk is semantic confusion because `ISP=0`, `SP=1`, `NONE=2` contradict older comments.
