# Research: sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/event.c

Source group: `group-002848-501025ab324e`
Grouped report: `Docs/researches/groups/group-002848-501025ab324e_research.md`

## `sources/bpf-next/drivers/net/wireless/quantenna/qtnfmac/event.c`
This file is the asynchronous event decoder: it parses firmware `qlink_event` SKBs, validates payload/TLV structure, checks interface mode assumptions, and converts events into cfg80211 notifications such as station add/remove, connect/disconnect, scan results/completion, channel switch, radar, external auth, MIC failure, and OWE update. Key symbols are `qtnf_event_parse()`, `qtnf_event_process_skb()`, `qtnf_event_work_handler()`, and the individual handlers like `qtnf_event_handle_bss_join()` and `qtnf_event_handle_scan_results()`. It depends on `core.h`, cfg80211, `qlink.h`, `qlink_util.h`, and transport event queuing; main risks are malformed firmware payloads, vif-type/state mismatches, and temporary IE buffer handling. Best study path is the dispatch table in `qtnf_event_parse()`, then station vs STA-client event families.
