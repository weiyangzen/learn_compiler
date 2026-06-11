# Research: sources/bpf-next/include/linux/dlm.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dlm.h`
Purpose: kernel API for the distributed lock manager. It defines lockspace lifecycle, recovery callbacks, and asynchronous lock/unlock operations.

Important symbols: `struct dlm_slot`, `struct dlm_lockspace_ops`, `dlm_new_lockspace()`, release-option constants, `dlm_release_lockspace()`, `dlm_lock()`, and `dlm_unlock()`. Dependencies come from `<uapi/linux/dlm.h>` for the public lock types/flags and status blocks.

Integration role: kernel subsystems create or join a named lockspace, optionally receive recovery phase callbacks, then submit asynchronous lock requests with AST/BAST handlers. Risks: callback context and recursion are explicitly called out, `DLM_LSFL_SOFTIRQ` changes callback context strength, and `dlm_lock()` returning 0 only means “queued”, not “granted”.

Study notes: the extensive comments are the contract. This header is less about types than about exact lifecycle and callback semantics.
