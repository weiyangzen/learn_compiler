# Research: sources/bpf-next/net/sched/em_text.c

Source group: `group-004131-b1da84809764`
Grouped report: `Docs/researches/groups/group-004131-b1da84809764_research.md`

## `sources/bpf-next/net/sched/em_text.c`
Purpose: ematch that searches for text/pattern occurrences inside a bounded skb byte range using the kernel textsearch subsystem.

Important symbols/configuration: `text_match` records layer-relative start/end offsets and a prepared `ts_config`. `em_text_change()` validates range ordering and prepares the textsearch engine with the named algorithm and pattern.

Dependencies: kernel textsearch API (`textsearch_prepare`, `skb_find_text`, `textsearch_destroy`), tc packet layer helpers, and RTNL for the autoload retry path.

Integration role: runtime matching computes absolute `from`/`to` offsets from per-layer bases and asks `skb_find_text()` whether the configured pattern exists in that interval. Dump serializes algorithm name, offsets/layers, and the compiled pattern bytes.

Risks: autoload behavior is unusual: if the algorithm module had to be auto-loaded, `change()` returns `-EAGAIN` after loading so the caller retries; layer/offset ordering must already define a sane search window; runtime cost depends on chosen textsearch algorithm and window size.

Study notes: the retry logic in `em_text_change()` is the non-obvious part. Otherwise this file is a thin wrapper around textsearch.
