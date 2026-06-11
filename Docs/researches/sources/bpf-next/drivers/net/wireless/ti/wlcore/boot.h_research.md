# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/boot.h

Source group: `group-002915-5d72391fdd46`
Grouped report: `Docs/researches/groups/group-002915-5d72391fdd46_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/boot.h`
Declares shared boot helpers and the `wl1271_static_data` layout returned by firmware after boot, plus constants for version-string length, init-loop polling, and wakeup command values. Integration role is the small ABI contract between boot code and lower drivers that interpret static-data private tails. Study note: `struct wl1271_static_data` ends with flexible `priv[]`, which is why lower drivers publish `wl->static_data_priv_len` and then parse their own tail layouts.
