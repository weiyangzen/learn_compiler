# Research: sources/bpf-next/net/netfilter/xt_LOG.c

Source group: `group-004115-164fb4d47bb4`
Grouped report: `Docs/researches/groups/group-004115-164fb4d47bb4_research.md`

## `sources/bpf-next/net/netfilter/xt_LOG.c`
- Purpose: `LOG` target for IPv4/IPv6 syslog-style packet logging through netfilter logger infrastructure.
- Key symbols: `log_tg()`, `xt_log_info` validation in `log_tg_check()`, logger ref management in check/destroy.
- Dependencies: `nf_log_packet`, per-family logger acquisition via `nf_logger_find_get`, optional autoload of `nf_log_syslog` unless nft-compat path suppresses it.
- Integration role: emits log records and continues rule traversal.
- Risks/study notes: strict prefix NUL-termination and `level < 8`; module availability can affect rule insertion time due to lazy logger loading.
