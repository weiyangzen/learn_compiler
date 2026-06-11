# Research: sources/bpf-next/net/bridge/netfilter/ebt_nflog.c

Source group: `group-004041-8e26d7953114`
Grouped report: `Docs/researches/groups/group-004041-8e26d7953114_research.md`

## `sources/bpf-next/net/bridge/netfilter/ebt_nflog.c`
Purpose: ebtables target that sends bridge packets to NFLOG/ULOG-style netfilter logging groups.

Important symbols/configuration: `ebt_nflog_tg()` fills `struct nf_loginfo` with copy length, group, threshold, and prefix; `ebt_nflog_tg_check()` validates flags and ensures prefix NUL termination.

Dependencies and integration: xtables target `"nflog"`; delegates entirely to `nf_log_packet()` with `NF_LOG_TYPE_ULOG`.

Risks: logging rate/volume is externally controlled and can be expensive; unlike `ebt_log.c`, there is little protocol parsing here, so correctness depends mostly on nf_log backend behavior.

Study notes: this is the modern logging target relative to direct syslog logging.
