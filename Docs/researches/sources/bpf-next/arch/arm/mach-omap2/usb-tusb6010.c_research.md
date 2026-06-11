# Research: sources/bpf-next/arch/arm/mach-omap2/usb-tusb6010.c

Source group: `group-000707-f50fa82d7bd1`
Grouped report: `Docs/researches/groups/group-000707-f50fa82d7bd1_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/usb-tusb6010.c`
Purpose: board-side setup for a TUSB6010 MUSB device on GPMC, including async/sync CS programming and runtime retiming when the chip clock source changes. Important symbols are `tusb_set_async_mode()`, `tusb_set_sync_mode()`, `tusb6010_platform_retime()`, static `tusb_device`, and `tusb6010_setup_interface()`. Integration role: allocates/programs two GPMC chip-select windows, fills platform resources/data, and registers the `musb-tusb` platform device. Risks/study: global static state assumes a single device, `dmachan` is unused here, and failures can leave partially requested/programmed GPMC CS regions.
