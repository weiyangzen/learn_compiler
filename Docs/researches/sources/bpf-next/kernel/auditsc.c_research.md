# Research: sources/bpf-next/kernel/auditsc.c

Source group: `group-003898-fd943bc7291b`
Grouped report: `Docs/researches/groups/group-003898-fd943bc7291b_research.md`

## `sources/bpf-next/kernel/auditsc.c`
- Purpose: core syscall/io_uring audit implementation for per-task `audit_context` lifecycle, rule matching, object collection, and record emission.
- Important symbols: `audit_filter_rules()` is the central rule evaluator across task creds, syscall metadata, inode/name objects, LSM props, argv, perms, and field comparisons; `__audit_syscall_entry()/__audit_syscall_exit()` and `__audit_uring_entry()/__audit_uring_exit()` bracket execution; `audit_log_exit()` assembles multi-record events; `audit_reset_context()` aggressively reinitializes reusable context state.
- Data structures: linked aux payloads (`audit_aux_data_*`), tree watch refs (`audit_tree_refs`), per-name objects in `ctx->names_list`, cached target pid/cred/LSM info, and special-case payload unions in `audit_context`.
- Dependencies: audit core helpers from `"audit.h"`, task credentials, RCU, fs/namei/path handling, LSM hooks (`security_*getlsmprop*`, `security_audit_rule_match()`), netfilter audit op enums, capability/filecap helpers, mq/ipc/socket/syscall helpers.
- Integration role: this file is the sink for many kernel hooks: process creation (`audit_alloc()`), syscall entry/exit, path lookup (`__audit_getname`, `__audit_inode`, `__audit_inode_child`), exec/capset/module/IPC/MQ/socket/fanotify/netfilter/time/seccomp/core-dump events, plus watch/tree matching for inode-based filters.
- Risks: lots of concurrency-sensitive code around RCU, rename seqlock walks, and deferred cleanup; logging paths depend on subtle `ctx->state/current_state/prio` transitions; OOM in tree tracking or aux allocation can intentionally promote events to auditable records; `audit_log_execve_info()` handles user memory carefully but can kill the task on `-EFAULT`.
- Study notes: track the state machine around `AUDIT_CTX_UNUSED/SYSCALL/URING`, `AUDIT_STATE_*`, and `AUDITSC_*`; compare filter-time data collection vs emit-time formatting; watch how inode/name collection and tree refs feed later exit-time filtering.
