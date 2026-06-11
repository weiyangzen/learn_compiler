# Research: sources/bpf-next/drivers/net/wireless/ti/wl18xx/debugfs.c

Source group: `group-002915-5d72391fdd46`
Grouped report: `Docs/researches/groups/group-002915-5d72391fdd46_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl18xx/debugfs.c`
Exports wl18xx firmware statistics and controls through debugfs using wlcore debugfs macros plus custom file operations. It creates per-field stat files for the full `wl18xx_acx_statistics` layout, a binary `conf` reader that serializes wlcore and wl18xx private config with a header, and writable controls for clearing stats, triggering radar detection, toggling dynamic FW traces, and optionally radar debug mode. Dependencies include runtime PM, wl18xx ACX/cmd helpers, cfg80211 certification config, and debugfs helper macros from wlcore. Risks/study notes: `conf_read()` emits an on-disk blob format tied to `WL18XX_CONF_*`; write handlers generally silently no-op if `wl->state != WLCORE_STATE_ON`; radar debug mode loops over AP vifs and pushes generic config without checking per-call errors.
