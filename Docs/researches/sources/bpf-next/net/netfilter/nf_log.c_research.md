# Research: sources/bpf-next/net/netfilter/nf_log.c

Source group: `group-004110-cdfc7a92dc47`
Grouped report: `Docs/researches/groups/group-004110-cdfc7a92dc47_research.md`

## `sources/bpf-next/net/netfilter/nf_log.c`
- Purpose: central netfilter logger registry and per-net logger binding infrastructure, plus proc/sysctl exposure and emergency log buffer helpers.
- Important symbols: `nf_log_set()/unset()`, `nf_log_register()/unregister()`, `nf_log_bind_pf()/unbind_pf()`, `nf_logger_find_get()/put()`, `nf_log_packet()`, `nf_log_trace()`, `nf_log_buf_open()/add()/close()`, `netfilter_log_init()`.
- Key state/config: global `loggers[pf][type]`, per-net `net->nf.nf_loggers`, `nf_log_mutex`, sysctl `nf_log_all_netns`, proc entry `nf_log`, sysctl tree `net/netfilter/nf_log/*`.
- Dependencies: RCU, module refcounting, pernet ops, procfs/sysctl.
- Integration role: shared control plane used by concrete logger modules such as `nf_log_syslog.c`; packets call into this registry rather than a hard-coded backend.
- Risks: registry has both global logger registration and per-net default binding; callers must balance `nf_logger_find_get/put`; emergency buffer path disables bottom halves until returned.
- Study notes: distinguish three layers: global available loggers, per-net selected logger, and formatting/output performed elsewhere.
