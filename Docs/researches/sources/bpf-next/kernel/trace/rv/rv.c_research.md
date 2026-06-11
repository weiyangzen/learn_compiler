# Research: sources/bpf-next/kernel/trace/rv/rv.c

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/rv.c`
Purpose/integration: core RV monitor registry and tracefs control plane. It owns monitor lists, nesting/container semantics, enable/disable/reset paths, task-monitor slot accounting, and the `rv/` tracefs interface (`available_monitors`, `enabled_monitors`, `monitoring_on`, per-monitor dirs).  
Symbols/config/deps: central routines include `rv_get_task_monitor_slot()`, `rv_is_nested_monitor()`, `rv_is_container_monitor()`, `rv_enable_monitor()`, `rv_disable_monitor()`, `rv_register_monitor()`, `rv_unregister_monitor()`, `rv_init_interface()`, and helpers for seq_file/file operations. It depends on `tracefs`, tracepoint synchronization, reactors population, and guard macros.  
Risks/study notes: correctness hinges on `rv_interface_lock` plus `tracepoint_synchronize_unregister()` after disable/toggle operations; container enable/disable iterates children by list order, so registration ordering is semantically important; `monitoring_on` stops event processing without detaching probes, requiring reset-before-reenable to resync state.
