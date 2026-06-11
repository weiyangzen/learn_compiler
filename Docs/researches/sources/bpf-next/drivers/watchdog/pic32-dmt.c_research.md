# Research: sources/bpf-next/drivers/watchdog/pic32-dmt.c

Source group: `group-003515-450f3ebdba82`
Grouped report: `Docs/researches/groups/group-003515-450f3ebdba82_research.md`

## `sources/bpf-next/drivers/watchdog/pic32-dmt.c`
Microchip PIC32 Deadman Timer driver using direct register access plus PIC32-specific `SET/CLR` register aliases from platform data headers. Core flow is `dmt_keepalive()`’s two-key windowed clear sequence, timeout discovery from `DMTPSCNT_REG` and the input clock, and boot-status detection by temporarily mapping the reset block and clearing `RESETCON_DMT_TIMEOUT`. Main risk is the file-global `pic32_dmt_wdd`: multiple device instances would share one watchdog_device structure.
