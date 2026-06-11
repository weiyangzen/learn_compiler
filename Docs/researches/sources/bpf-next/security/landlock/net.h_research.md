# Research: sources/bpf-next/security/landlock/net.h

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/landlock/net.h`
Purpose: declaration and feature-gating wrapper for network hooks/rule insertion. Important symbols: `landlock_add_net_hooks()` and `landlock_append_net_rule()`, with `-EAFNOSUPPORT` fallback when `CONFIG_INET` is disabled. Dependencies: `ruleset.h`, `setup.h`. Integration role: keeps non-network kernels buildable while preserving syscall behavior for unsupported net rules. Risks/study notes: callers must tolerate runtime `-EAFNOSUPPORT` despite Landlock otherwise being enabled.
