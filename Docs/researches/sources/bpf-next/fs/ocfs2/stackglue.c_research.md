# Research: sources/bpf-next/fs/ocfs2/stackglue.c

Source group: `group-003647-08aa17123e39`
Grouped report: `Docs/researches/groups/group-003647-08aa17123e39_research.md`

## `sources/bpf-next/fs/ocfs2/stackglue.c`
- Purpose: central stack abstraction layer that lets OCFS2 mount logic use either the classic `"o2cb"` stack or the `"user"` stack through a single plugin interface.
- Important globals/config: `locking_max_version`, `cluster_stack_name`, `active_stack`, plugin registry `ocfs2_stack_list`, sysctl `fs/ocfs2/nm/hb_ctl_path`, and sysfs attributes under `/sys/fs/ocfs2/`.
- Core flow: `ocfs2_cluster_connect()` allocates `ocfs2_cluster_connection`, validates requested locking protocol against `locking_max_version`, resolves/pins the stack driver via `ocfs2_stack_driver_get()`, then delegates to plugin `->connect()`. All DLM/plock exports are thin wrappers over `active_stack->sp_ops`.
- Plugin lifecycle: `ocfs2_stack_glue_register/unregister()` publish stack plugins and copy the current max protocol into each plugin’s `sp_max_proto`; `request_module("ocfs2_stack_%s", ...)` provides lazy loading.
- Userspace integration: `ocfs2_cluster_hangup()` invokes `ocfs2_hb_ctl -K -u <group>` via `call_usermodehelper()` after unmount to satisfy tooling expectations.
- Risks: stack selection is process-global, not per-mount; many exported helpers assume `active_stack` is valid; `ocfs2_loaded_cluster_plugins_show()` writes with `snprintf(buf, remain, ...)` instead of advancing `buf`, so multi-plugin output looks suspect; label-length matching is rigid and enforced at runtime.
