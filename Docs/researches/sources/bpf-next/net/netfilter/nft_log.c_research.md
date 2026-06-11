# Research: sources/bpf-next/net/netfilter/nft_log.c

Source group: `group-004113-b7144d81df8a`
Grouped report: `Docs/researches/groups/group-004113-b7144d81df8a_research.md`

## `sources/bpf-next/net/netfilter/nft_log.c`
Purpose: implement nft `"log"` with either syslog/audit-style logging or netlink ULOG/NFLOG-style logging. Important symbols are `struct nft_log`, `nft_log_eval_audit()`, `nft_log_init()` type selection and logger acquisition, and `nft_log_modprobe()` fallback module loading. Dependencies/integration: ties into audit, nf_log/nf_logger infrastructure, netlink-configured prefix/level/group/flags, and uses a shared empty-prefix singleton. Risks/study notes: `AUDIT` level bypasses logger acquisition, while regular loggers require family/type availability; init rules prohibit mixing incompatible attribute sets.
