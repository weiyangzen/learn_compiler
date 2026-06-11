# Research: sources/bpf-next/drivers/net/wireless/ti/wl18xx/event.h

Source group: `group-002915-5d72391fdd46`
Grouped report: `Docs/researches/groups/group-002915-5d72391fdd46_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl18xx/event.h`
Defines wl18xx mailbox event bit assignments, radar-type enum, and packed `wl18xx_event_mailbox` layout. This is core ABI data shared between firmware, `event.c`, and wlcore’s mailbox allocation size in `wl18xx_probe()`. Important symbols include event bits like `SCAN_COMPLETE_EVENT_ID`, `RADAR_DETECTED_EVENT_ID`, scheduled-scan events, smart-config events, and `FW_LOGGER_INDICATION`. Study note: the mailbox includes both fixed counters/bitmaps and variable-content smart-config payload buffers, so total structure sizing matters for transport buffers.
