# Research: sources/bpf-next/include/net/netfilter/nf_log.h

Source group: `group-003837-7886f92afca5`
Grouped report: `Docs/researches/groups/group-003837-7886f92afca5_research.md`

## `sources/bpf-next/include/net/netfilter/nf_log.h`
Declares the netfilter logging backend API: `nf_logger`, `nf_loginfo`, logger registration/binding helpers, packet/trace logging entry points, and a small formatted log buffer helper. The main risk is union misuse in `nf_loginfo` and backend lifetime/reference mistakes around `nf_logger_find_get()` / `nf_logger_put()`, especially since behavior can vary per network namespace via `nf_log_set()` and `sysctl_nf_log_all_netns`.
