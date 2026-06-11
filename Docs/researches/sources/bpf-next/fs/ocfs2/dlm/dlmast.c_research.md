# Research: sources/bpf-next/fs/ocfs2/dlm/dlmast.c

Source group: `group-003640-fa5feafd395d`
Grouped report: `Docs/researches/groups/group-003640-fa5feafd395d_research.md`

## `sources/bpf-next/fs/ocfs2/dlm/dlmast.c`
Implements AST/BAST queueing, cancellation rules, local callback delivery, remote proxy AST transport, and the inbound proxy AST handler. Key paths are `__dlm_queue_ast()`, `__dlm_queue_bast()`, `dlm_should_cancel_bast()`, `dlm_update_lvb()`, `dlm_do_local_ast()/bast()`, `dlm_do_remote_ast()`, `dlm_proxy_ast_handler()`, and `dlm_send_proxy_ast_msg()`. It depends directly on the cluster TCP transport (`o2net_send_message_vec()`), DLM lock/resource state, and lock value block rules. Risks are high around locking/refcount order (`dlm->ast_lock`, `lock->spinlock`, `res->spinlock`), stale/cancelled BAST handling, and remote AST delivery during recovery/migration; study how list membership and `*_pending` flags interact with granted/converting/blocked transitions.
