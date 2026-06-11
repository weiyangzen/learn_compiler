# Research: sources/bpf-next/drivers/net/wireless/ti/wl18xx/Makefile

Source group: `group-002915-5d72391fdd46`
Grouped report: `Docs/researches/groups/group-002915-5d72391fdd46_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl18xx/Makefile`
Builds the wl18xx module from `main.o acx.o tx.o io.o debugfs.o scan.o cmd.o event.o` when `CONFIG_WL18XX` is enabled. Integration role is to assemble the family-specific implementation that plugs into wlcore via `wlcore_ops`. Study note: scan, command, event, and ACX handling are split into separate compilation units, which mirrors the firmware interface domains.
