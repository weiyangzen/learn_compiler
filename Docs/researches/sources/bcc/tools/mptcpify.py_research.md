# Research: sources/bcc/tools/mptcpify.py

Source group: `group-000080-ef043ae8fb10`
Grouped report: `Docs/researches/groups/group-000080-ef043ae8fb10_research.md`

## `sources/bcc/tools/mptcpify.py`
- Purpose: forces eligible `socket()` calls to use `IPPROTO_MPTCP` instead of TCP by modifying the kernel return path of `update_socket_protocol`.
- Important symbols/config: BPF program uses `KMOD_RET(update_socket_protocol, ...)` and consults `work_mode` plus `support_apps` hash keyed by `TASK_COMM_LEN` names; mode `0` affects all apps, mode `1` only listed targets.
- Dependencies/integration: requires `BPF.support_fmod_ret()` and attaches with `attach_fmod_ret`; userspace seeds the app whitelist map from `-t`.
- Risks/study notes: filtering is by `comm`, so truncated process names and wrapper processes can matter; logic affects only AF_INET/AF_INET6 stream sockets with protocol `0` or `IPPROTO_TCP`; script blocks forever on `signal.pause()` and does no stats/reporting.
