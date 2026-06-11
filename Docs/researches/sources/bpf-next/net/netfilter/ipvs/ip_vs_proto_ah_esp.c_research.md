# Research: sources/bpf-next/net/netfilter/ipvs/ip_vs_proto_ah_esp.c

Source group: `group-004106-1f1aaa7d0b9b`
Grouped report: `Docs/researches/groups/group-004106-1f1aaa7d0b9b_research.md`

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_proto_ah_esp.c`
Defines lightweight protocol handlers for IPsec AH and ESP traffic by mapping them to an ISAKMP/UDP control connection model on port 500. Key helpers synthesize `ip_vs_conn_param` using virtual UDP tuples (`ah_esp_conn_fill_param_proto`) and reuse generic conn lookup functions for input/output matching; `conn_schedule` always returns `NF_ACCEPT` because AH/ESP packets are treated as related traffic only. Dependencies are IPVS protocol registration plus generic conn lookup/debug helpers. Main study note: this is intentionally not doing full AH/ESP LB semantics, just enough linkage for related-control tracking.
