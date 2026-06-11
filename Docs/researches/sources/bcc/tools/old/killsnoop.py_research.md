# Research: sources/bcc/tools/old/killsnoop.py

Source group: `group-000081-4ea710fbd56b`
Grouped report: `Docs/researches/groups/group-000081-4ea710fbd56b_research.md`

## `sources/bcc/tools/old/killsnoop.py`
Purpose: traces `kill(2)` issuance and result codes. Important symbols: per-PID temporary maps `args_pid`/`args_sig`, `kprobe__sys_kill`, `kretprobe__sys_kill`, and user-side failed-only filtering. Dependencies/integration: relies on legacy syscall symbol `sys_kill` and `ctx->ax` return extraction. Risks/study notes: syscall wrapper names vary widely on newer kernels/arches, so this is clearly archival; temporary maps are required because return probe only sees the caller PID and result.
