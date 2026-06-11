# Research: sources/bpf-next/samples/landlock/sandboxer.c

Source group: `group-004180-832f87db0780`
Grouped report: `Docs/researches/groups/group-004180-832f87db0780_research.md`

## `sources/bpf-next/samples/landlock/sandboxer.c`
- Purpose: userspace launcher that builds a Landlock ruleset from environment variables, applies it to itself, and `execvpe()`s a target command.
- Key symbols: syscall fallbacks for `landlock_create_ruleset/add_rule/restrict_self`; env-driven policy names `LL_FS_RO`, `LL_FS_RW`, `LL_TCP_BIND`, `LL_TCP_CONNECT`, `LL_SCOPED`, `LL_FORCE_LOG`; `populate_ruleset_fs()` and `populate_ruleset_net()` add path and port rules; ABI downgrading logic trims unsupported access bits from `ruleset_attr`.
- Dependencies/integration: depends on `linux/landlock.h`, `prctl(PR_SET_NO_NEW_PRIVS)`, and the running kernel’s supported Landlock ABI.
- Risks/study notes: environment variables are mandatory for filesystem policy and then unset to avoid leaking to the sandboxed process; the ABI-switch block is central study material because it documents progressive feature addition through ABI 9.
