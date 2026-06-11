# Research: sources/bcc/tools/deadlock.c

Source group: `group-000079-ccdddd6e3371`
Grouped report: `Docs/researches/groups/group-000079-ccdddd6e3371_research.md`

## `sources/bcc/tools/deadlock.c`
Purpose: kernel-side state tracking for lock-order inversion detection in a traced process.
Important symbols/config: `thread_to_held_mutexes` maps TID to up to `MAX_HELD_MUTEXES` currently held locks; `edges` stores observed lock-order edges with acquisition stack IDs and comm; `thread_to_parent` stores clone parent metadata; `stack_traces` captures user stacks.
Dependencies/integration: intended for user-space uprobes on lock/unlock symbols plus a clone kretprobe; `MAX_THREADS/MAX_EDGES/MAX_TRACES` are compile-time placeholders filled by `deadlock.py`.
Risks/study notes: fixed held-lock bound means excess nesting is dropped; self-lock recursion is suppressed to reduce noise, so recursive-mutex deadlocks are not representable; uses unrolled loops and BPF map updates heavily, so verifier and memory limits are central constraints.
