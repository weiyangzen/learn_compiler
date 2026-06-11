# Research: sources/bcc/tools/old/offwaketime.py

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/old/offwaketime.py`
Purpose: early blocked-time aggregator combining target off-CPU kernel stacks with waker kernel stacks. Important symbols: `key_t` target/waker stack arrays, `wokeby` map, manual `get_frame()`, and paired probes on `finish_task_switch` and `try_to_wake_up`. Dependencies/integration: kernel-only/x86_64 proof-of-concept, with folded output encoding target stack, delimiter, then waker stack. Risks/study notes: fixed stack depths (`MAXWDEPTH=10`, `MAXTDEPTH=20`), no user-stack support, and wake attribution is opportunistic via `wokeby`; useful for understanding evolution toward `BPF_STACK_TRACE`-based modern tooling.
