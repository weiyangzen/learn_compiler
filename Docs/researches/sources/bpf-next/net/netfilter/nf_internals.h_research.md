# Research: sources/bpf-next/net/netfilter/nf_internals.h

Source group: `group-004110-cdfc7a92dc47`
Grouped report: `Docs/researches/groups/group-004110-cdfc7a92dc47_research.md`

## `sources/bpf-next/net/netfilter/nf_internals.h`
- Purpose: internal netfilter declarations and shared constants used across implementation files.
- Important symbols: `CTA_FILTER_F_*` filter-bit definitions, prototypes for `nf_queue_nf_hook_drop()`, `netfilter_log_init()`, conditional lwtunnel init/fini, raw hook entry insert/delete helpers.
- Dependencies: generic list/skbuff/netdevice headers; optional `CONFIG_LWTUNNEL`.
- Integration role: private cross-file interface layer inside `net/netfilter/`.
- Risks: consumers must treat this as internal ABI only; bit definitions are tied to conntrack netlink tuple filtering expectations.
- Study notes: useful as a map of cross-file coupling points in this subset.
