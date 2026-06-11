# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/scan.h

Source group: `group-002917-42a1a3b34578`
Grouped report: `Docs/researches/groups/group-002917-42a1a3b34578_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/scan.h`
- Purpose: public scan definitions shared across wlcore code.
- Important symbols/configuration: exports scan entry points, timeout `WL1271_SCAN_TIMEOUT`, scan-state enum, `struct conn_scan_ch_params`, sched-scan SSID structures, `struct wlcore_scan_channels`, and scan-type/filter enums.
- Dependencies: includes `wlcore.h`; struct layout is firmware-command-facing and uses packed fields/LE types.
- Integration role: configuration/ABI header for common scan setup and lower-level scan command builders implemented elsewhere.
- Risks: constants like `MAX_CHANNELS_5GHZ`, `SCHED_SCAN_MAX_SSIDS`, and packed struct formats are firmware-facing contracts.
- Study notes: comments explain why some maxima are larger than a specific chip family actually uses; this matters when comparing wl12xx and wl18xx code paths.
