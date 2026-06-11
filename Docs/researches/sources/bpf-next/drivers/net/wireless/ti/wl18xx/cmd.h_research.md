# Research: sources/bpf-next/drivers/net/wireless/ti/wl18xx/cmd.h

Source group: `group-002915-5d72391fdd46`
Grouped report: `Docs/researches/groups/group-002915-5d72391fdd46_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl18xx/cmd.h`
Defines packed wl18xx command payloads for channel switch, smart-config, DFS radar debug, DFS master restart, and CAC start/stop. These structs are consumed by `cmd.c` and sent through `wl1271_cmd_send()`, so field order and sizes are ABI relevant. The header also declares the wl18xx command entry points used from `main.c` op wiring. Study note: CAC start and stop share a common `wlcore_cmd_cac_start` layout.
