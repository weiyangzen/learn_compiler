# Research: sources/bpf-next/arch/arm/mach-omap2/usb-tusb6010.h

Source group: `group-000707-f50fa82d7bd1`
Grouped report: `Docs/researches/groups/group-000707-f50fa82d7bd1_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/usb-tusb6010.h`
Purpose: declaration of `tusb6010_setup_interface()` for board files. Integration role: narrow API boundary between board init and the GPMC/TUSB6010 setup implementation. Risk/study: interface includes `dmachan` although the implementation does not consume it in this file.
