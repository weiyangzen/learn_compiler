# Research: sources/bpf-next/net/netfilter/xt_helper.c

Source group: `group-004116-c7d20a678715`
Grouped report: `Docs/researches/groups/group-004116-c7d20a678715_research.md`

## `sources/bpf-next/net/netfilter/xt_helper.c`
- Purpose: `helper` match for related connections based on the conntrack helper attached to the master connection.
- Key symbols: `helper_mt()` walks `ct -> master -> nf_conn_help -> helper`; empty `info->name` matches any helper, otherwise it compares against `helper->name`.
- Dependencies/integration: depends on conntrack and conntrack helper infrastructure, with netns reference acquisition in `helper_mt_check()`.
- Risks/study notes: matching only applies to packets with a conntrack entry that is itself related to a master flow; the string compare uses `strncmp(..., strlen(helper->name))`, so studying exact userspace semantics around prefixes is worthwhile.
