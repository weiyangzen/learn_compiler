# Research: sources/bpf-next/net/netfilter/xt_NFLOG.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/xt_NFLOG.c`
- Purpose: `NFLOG` target sending packet logs to nfnetlink_log userspace groups.
- Key symbols: `nflog_tg()`, `xt_nflog_info` validation, logger ref acquisition for `NF_LOG_TYPE_ULOG`.
- Dependencies: `nf_log_packet`, `nf_logger_find_get`, optional autoload of `nfnetlink_log`.
- Integration role: log-to-netlink counterpart of `LOG`; rule traversal continues.
- Risks/study notes: `flags` are masked and only `XT_NFLOG_F_COPY_LEN` is translated here; prefix must be properly terminated.
