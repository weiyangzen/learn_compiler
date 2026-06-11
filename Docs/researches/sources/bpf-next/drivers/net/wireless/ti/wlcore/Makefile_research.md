# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/Makefile

Source group: `group-002915-5d72391fdd46`
Grouped report: `Docs/researches/groups/group-002915-5d72391fdd46_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/Makefile`
Builds the wlcore common core from main/cmd/io/event/tx/rx/ps/acx/boot/init/debugfs/scan/sysfs/vendor_cmd and optional `testmode.o`, plus separate bus modules for SPI and SDIO. Integration role is the code-assembly definition for the shared driver framework consumed by wl12xx/wl18xx lower drivers. Study note: scan, boot, and ACX logic seen in this work item are explicitly part of the common object set.
