# Research: sources/bpf-next/kernel/trace/rv/monitors/deadline/deadline.h

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/deadline/deadline.h`
Purpose/integration: shared helper header for deadline-family RV monitors; bridges sched-deadline tasks/servers, syscall policy changes, and DA/HA storage lifecycle.  
Symbols/config/deps: exports `rv_deadline` and `rv_ext_sched_class`; helpers include `should_skip_syscall_handle()`, `is_supported_type()`, `get_entity_id()`, `get_server_type()`, `extract_params()`, and, under `RV_MON_TYPE`, `get_server()`, `init_storage()`, `handle_newtask()`, `handle_exit()`. It depends on sched-deadline internals, syscall arg extraction, tracepoint-visible `sched_dl_entity`, and monitor DA helpers such as `da_create_storage()`/`da_get_target_by_id()`.  
Risks/study notes: server IDs are negative CPU-derived synthetic IDs, so monitor code must keep task/server namespaces disjoint; `get_server()` assumes the task is enqueued; syscall parsing intentionally ignores most of `sched_attr`; dummy syscall numbers suppress handlers on unsupported architectures.
