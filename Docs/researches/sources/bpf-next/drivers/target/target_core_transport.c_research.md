# Research: sources/bpf-next/drivers/target/target_core_transport.c

Source group: `group-003359-18fea4d1870a`
Grouped report: `Docs/researches/groups/group-003359-18fea4d1870a_research.md`

## `sources/bpf-next/drivers/target/target_core_transport.c`
- Purpose: core transport engine for command/session lifetime, submission/completion workqueues, memory/SGL handling, sense translation, queue-full retry handling, TMR dispatch, session registration, and shutdown coordination.
- Important symbols/configuration:
  - Global infrastructure: kmem caches (`se_sess_cache`, `se_ua_cache`, PR/ALUA caches), workqueues (`target_completion_wq`, `target_submission_wq`), MIB index allocator.
  - Session/command setup: `transport_alloc_session*()`, `target_setup_session()`, `target_init_cmd()`, `target_submit_prep()`, `target_submit()`.
  - Command execution/completion: `transport_generic_new_cmd()`, `target_execute_cmd()`, `__target_execute_cmd()`, `target_complete_cmd_with_sense()`, `target_complete_ok_work()`, `transport_generic_request_failure()`.
  - Lifetime/refcount control: `target_get_sess_cmd()`, `target_put_sess_cmd()`, `transport_wait_for_tasks()`, `target_stop_cmd_counter()`, `target_wait_for_cmds()`, `transport_clear_lun_ref()`.
  - Queue-full / retry and task-attribute scheduling: `transport_handle_queue_full()`, `target_qf_do_work()`, `target_handle_task_attr()`, `target_do_delayed_work()`.
- Dependencies:
  - Calls deep into ALUA, PR, UA, SBC DIF helpers, backend `transport` ops, and frontend fabric `se_tfo` callbacks (`queue_status`, `queue_data_in`, `write_pending`, `release_cmd`, `check_stop_free`, `queue_tm_rsp`).
  - Uses percpu refs, workqueues, scatterlists, vmap/kmap, sbitmap queues, tracepoints, and many target-core internal flags/states.
- Integration role: this is the central execution/runtime layer tying fabrics, sessions, LUNs, devices, and backend transports together. Almost every command passes through this file for initialization, size checks, memory binding, execution, completion, and teardown.
- Risks:
  - Concurrency complexity is high: command state bits, krefs, percpu refs, delayed task-attribute barriers, queue-full retries, and abort paths all interleave.
  - Error semantics are protocol-visible; `sense_reason_t` translation and overflow/underflow handling define initiator-facing behavior.
  - Memory ownership varies by flag (`SCF_PASSTHROUGH_*`, bidi, COMPARE_AND_WRITE), so leaks/double-frees are easy regression points.
- Study notes:
  - Best reading order: session setup, `target_init_cmd()`/`target_submit_prep()`, `transport_generic_new_cmd()`, `target_execute_cmd()`, completion paths, then shutdown/refcount helpers.
  - The `sense_detail_table` is the authoritative mapping from internal errors to SCSI sense.
  - `transport_wait_for_tasks()` and `target_handle_abort()` are critical for understanding teardown correctness.
