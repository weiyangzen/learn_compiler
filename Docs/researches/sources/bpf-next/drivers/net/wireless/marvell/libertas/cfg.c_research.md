# Research: sources/bpf-next/drivers/net/wireless/marvell/libertas/cfg.c

Source group: `group-002824-759851a63809`
Grouped report: `Docs/researches/groups/group-002824-759851a63809_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/cfg.c`
- Purpose: cfg80211 integration layer for Libertas: channel/rate tables, scan/connect/IBSS logic, key handling, regulatory hints, and wiphy registration.
- Important symbols: `lbs_2ghz_channels`, `lbs_rates`, TLV builders (`lbs_add_*_tlv`), `lbs_ret_scan`, `lbs_scan_worker`, `lbs_cfg_connect`, `lbs_associate`, `lbs_join_ibss`, `lbs_cfg_register`.
- Dependencies: cfg80211/mac80211 APIs, Libertas command layer (`lbs_cmd_with_response`, `__lbs_cmd`), mesh helpers, firmware command/IE/TLV layouts from headers not shown here.
- Integration role: translates cfg80211 operations into Marvell firmware commands and translates scan/association results back into cfg80211 BSS/connect events.
- Risks: many commands are hand-built with raw TLVs and version-dependent behavior; malformed firmware responses can break scan parsing. Connect path mutates local key state before association succeeds. Internal scan/connect waiting uses timeouts and shared `scan_req`, so ordering matters.
- Study notes: scan intentionally chunks channels (`LBS_SCAN_BEFORE_NAP=4`) to limit off-channel time because firmware does not send PS-Poll/null-power-save frames correctly.
