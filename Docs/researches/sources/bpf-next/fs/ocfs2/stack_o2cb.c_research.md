# Research: sources/bpf-next/fs/ocfs2/stack_o2cb.c

Source group: `group-003646-fe97bd3f8834`
Grouped report: `Docs/researches/groups/group-003646-fe97bd3f8834_research.md`

## `sources/bpf-next/fs/ocfs2/stack_o2cb.c`
- Purpose: Bridges OCFS2’s generic cluster stack abstraction to the classic `o2cb` stack and `o2dlm` lock manager.
- Important symbols: `flags_to_o2dlm()` translates OCFS2 DLM flags to `o2dlm`; `status_map[]` and `dlm_status_to_errno()` normalize `o2dlm` statuses into errno values expected by OCFS2; AST wrappers (`o2dlm_lock_ast_wrapper`, `o2dlm_blocking_ast_wrapper`, `o2dlm_unlock_ast_wrapper`) dispatch lock callbacks into OCFS2’s protocol layer; `o2cb_cluster_check()` verifies heartbeat plus network connectivity before joining a domain; `o2cb_cluster_connect()` registers the DLM domain and eviction callback; `o2cb_stack_ops` and `o2cb_stack` register the plugin.
- Dependencies/configuration: Tightly coupled to `cluster/nodemanager.h`, heartbeat, TCP, and DLM APIs from the o2cb stack; compile-time `#error` checks enforce lock-mode enum parity between OCFS2 and o2dlm.
- Integration role: This file is the runtime backend behind OCFS2 locking and recovery when mounted with the classic cluster stack. It supplies lock/unlock operations, node identity, LVB access, and eviction notification.
- Risks: Error translation is semantically important because dlmglue depends on distinct errno meanings for cancel/trylock cases; connectivity checks are intentionally racy but improve diagnosability; the unlock AST path special-cases `DLM_CANCELGRANT` to avoid a double-completion race.
- Study notes: Start with `o2cb_stack_ops` to see the exported contract, then inspect the errno/status mapping and `o2cb_cluster_check()` because they explain most behavior OCFS2 higher layers will observe.
