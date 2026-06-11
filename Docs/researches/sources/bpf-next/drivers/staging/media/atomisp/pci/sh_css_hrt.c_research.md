# Research: sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_hrt.c

Source group: `group-003331-63423a627ec2`
Grouped report: `Docs/researches/groups/group-003331-63423a627ec2_research.md`

## `sources/bpf-next/drivers/staging/media/atomisp/pci/sh_css_hrt.c`
Low-level hardware-runtime helpers: `sh_css_hrt_system_is_idle()` checks SP/ISP idle bits and FIFO channel emptiness, while `sh_css_hrt_sp_wait()` busy-waits until the SP becomes idle or a software IRQ fires. Dependencies are the inlined hardware access layers (`sp.h`, `isp.h`, `irq.h`, `fifo_monitor.h`, `event_fifo.h`); the main risk is polling-based wait logic with no real timeout/error escalation.
