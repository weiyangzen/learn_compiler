# Research: sources/bpf-next/drivers/net/wireless/intel/ipw2x00/libipw_geo.c

Source group: `group-002795-8400d14b2088`
Grouped report: `Docs/researches/groups/group-002795-8400d14b2088_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/ipw2x00/libipw_geo.c`
Purpose: channel/geography helper layer for `libipw_device`.
Important symbols/configuration: `libipw_is_valid_channel`, `libipw_channel_to_index`, `libipw_channel_to_freq`, `libipw_freq_to_channel`, `libipw_set_geo`, `libipw_get_channel_flags`, `libipw_get_channel`; sentinel `bad_channel`.
Dependencies: `libipw.h` channel/geo structs; no external policy beyond current `freq_band`/`mode`.
Integration role: shared mapping service used by scan reporting and channel validation; hardware drivers must populate `ieee->geo` before using these helpers.
Risks/study notes: 2.4GHz vs 5GHz selection sometimes uses `channel <= LIBIPW_24GHZ_CHANNELS`, which assumes numbering/layout knowledge; `freq_to_channel` divides by `100000`, so callers must pass frequency units consistent with that expectation; zeroed geo means all queries fail silently.
