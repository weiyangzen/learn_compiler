# Research: sources/bpf-next/net/netfilter/ipvs/ip_vs_app.c

Source group: `group-004104-8e7c35ea9a0a`
Grouped report: `Docs/researches/groups/group-004104-8e7c35ea9a0a_research.md`

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_app.c`
- Purpose: manages IPVS application helpers (“app modules”), including registration, per-port incarnations, connection binding, packet rewriting hooks, TCP sequence/ack adjustment, and `/proc/net/ip_vs_app`.
- Important symbols: exported APIs `register_ip_vs_app`, `unregister_ip_vs_app`, `register_ip_vs_app_inc`; lifetime helpers `ip_vs_app_inc_new/release/get/put`; packet hooks `ip_vs_app_pkt_{in,out}`; TCP sequence helpers `vs_fix_seq`, `vs_fix_ack_seq`, `vs_seq_update`; per-netns init/cleanup.
- Dependencies: IPVS protocol layer (`ip_vs_proto_get`, protocol `register_app`/`unregister_app` hooks), IPVS connection structs/flags, module refcounting, RCU for deferred incarnation free, procfs seq operations under `CONFIG_PROC_FS`.
- Integration role: app helpers are registered globally per netns, instantiated per protocol/port, then optionally bound to individual `ip_vs_conn` objects; for TCP, helper payload mangling can change packet length and the code tracks seq/ack deltas in both directions.
- Risks: helper lifetime is split between base app objects and per-port incarnations, so refcount/module-use handling is critical; sequence adjustment only applies to TCP and depends on correct `diff` reporting by helper callbacks; unregister assumes callers already quiesced RCU readers.
- Study notes: `register_ip_vs_app` rejects duplicate helper names per netns; procfs lists incarnations, not just base helper types; non-TCP helpers bypass the sequence machinery entirely.
