# Research: sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/commands.c

Source group: `group-002848-501025ab324e`
Grouped report: `Docs/researches/groups/group-002848-501025ab324e_research.md`

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/commands.c`
This is the firmware command marshalling layer: it allocates command SKBs, fills `qlink_*` request structs/TLVs, sends them over `qtnf_trans_send_cmd_with_resp()`, validates replies, and translates firmware result codes into Linux `-errno`. The most important symbols are `qtnf_cmd_send_with_reply()`, `qtnf_cmd_alloc_new_cmdskb()`, the TLV helpers, and the large set of cfg80211-facing operations (`start_ap`, `scan`, `connect`, key management, regulatory/channel/power/WoWLAN/OWE). It depends heavily on `core.h`, `bus.h`, `qlink.h`, `qlink_util.h`, cfg80211 types, and strict little-endian/TLV ABI layout; integration-wise it is the synchronous control plane between cfg80211/core logic and firmware. Main risks are ABI drift, aggregate buffer sizing mistakes, partial per-command bounds checks, and subtle reply/TLV parsing errors; best study path is helper functions first, then lifecycle/info queries, then AP/STA/scan/connect flows.
