# Research: sources/bpf-next/drivers/net/wireless/ti/wl18xx/scan.h

Source group: `group-002915-5d72391fdd46`
Grouped report: `Docs/researches/groups/group-002915-5d72391fdd46_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl18xx/scan.h`
Defines wl18xx scan command payloads: `tracking_ch_params`, probe-rate enum, `wl18xx_cmd_scan_params`, and `wl18xx_cmd_scan_stop`. Important details are the union between normal per-band channel arrays and tracking-channel layout, 32-entry 5 GHz channel capacity, periodic-scan control fields (`short_cycles_*`, `report_threshold`, `terminate_on_report`), and packed ABI layout. Integration role is shared by `scan.c` and firmware command submission through wlcore. Study note: comments make clear that the same command serves both normal and periodic scans with different field conventions.
