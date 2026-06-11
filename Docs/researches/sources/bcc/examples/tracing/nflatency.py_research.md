# Research: sources/bcc/examples/tracing/nflatency.py

Source group: `group-000064-d6cd59fa5dfe`
Grouped report: `Docs/researches/groups/group-000064-d6cd59fa5dfe_research.md`

## `sources/bcc/examples/tracing/nflatency.py`
Purpose: Python front-end plus embedded eBPF for measuring `nf_hook_slow` latency and printing a log2 histogram keyed by netfilter protocol, hook, and coarse TCP state. `build_src()` injects hook/protocol filters and time unit scaling into `BPF_SRC`; `bucket_desc()` maps numeric keys to `NF_HOOKS`/`NF_PROTOS`/`TCP_FLAGS`.

Important symbols/configuration: kernel maps are `sts` (`BPF_PERCPU_ARRAY`) for entry/return correlation and `dist` (`BPF_HISTOGRAM`) for latency buckets; the eBPF side inspects `struct sk_buff`, `nf_hook_state`, and raw TCP/IP headers. CLI switches `--proto`, `--hook`, `--interval`, `--duration`, `--nano` directly alter generated C.

Dependencies/integration/risk/study notes: depends on BCC’s kprobe/kretprobe naming convention for `nf_hook_slow` and on unstable direct `sk_buff` header access (`head + network_header/transport_header`), which the comments explicitly flag as kernel-fragile. `ip_proto` is only assigned on IPv4/IPv6 paths, so other `skb->protocol` values leave it undefined before the TCP check.
