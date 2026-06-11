# Research: sources/bpf-next/drivers/net/wireless/intel/ipw2x00/libipw_spy.c

Source group: `group-002795-8400d14b2088`
Grouped report: `Docs/researches/groups/group-002795-8400d14b2088_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/ipw2x00/libipw_spy.c`
Purpose: implementation of legacy Wireless Extensions spy/thrspy support on top of `libipw_device`.
Important symbols/configuration: `ipw_wx_set_spy/get_spy`, `ipw_wx_set_thrspy/get_thrspy`, `libipw_spy_update`, threshold event helper `iw_send_thrspy_event`.
Dependencies: WEXT `iw_handler`, `iw_spy_data`, `wireless_send_event`, `libipw.h`.
Integration role: RX path calls `libipw_spy_update` when spy is enabled; user space can configure tracked MACs and signal thresholds via wireless ioctls.
Risks/study notes: intentionally lockless update model relies on `spy_number` disable/enable and `smp_wmb`; only a small linear spy table is supported; this is pure legacy WEXT plumbing and not cfg80211-native.
