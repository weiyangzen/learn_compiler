# Research: sources/bpf-next/include/linux/sunrpc/rpc_pipe_fs.h

Source group: `group-003816-63aed5bd912f`
Grouped report: `Docs/researches/groups/group-003816-63aed5bd912f_research.md`

## `sources/bpf-next/include/linux/sunrpc/rpc_pipe_fs.h`
Purpose: defines the SUNRPC pipefs object model for kernel/userspace RPC upcalls and downcalls. Important symbols/config: `struct rpc_pipe_dir_head`, `rpc_pipe_dir_object`, `rpc_pipe_msg`, `rpc_pipe_ops`, `rpc_pipe`, `rpc_inode`, mount notifications, and helpers for client/cache directory creation plus message queueing. Dependencies/integration: used by auth/cache machinery and client-specific subdirectories under pipefs; net namespaces are explicit in many APIs. Risks/study notes: pipe message lifetime is stateful (`rpc_msg_is_inflight()` depends on `copied` and list membership); directory objects are shared resources that must be matched/remove-cleanly.
