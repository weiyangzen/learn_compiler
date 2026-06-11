# Research: sources/bpf-next/drivers/tee/optee/call.c

Source group: `group-003360-44bf9d4a414e`
Grouped report: `Docs/researches/groups/group-003360-44bf9d4a414e_research.md`

## `sources/bpf-next/drivers/tee/optee/call.c`
- Purpose: implements OP-TEE session/call/cancel logic, call-queue thread arbitration, shared-memory argument caching, and memory-type validation helpers.
- Important symbols/config: `optee_call_queue` helpers manage secure-world thread availability with optional reserved system-thread behavior; `optee_shm_arg_cache` caches argument buffers in shared memory; `optee_open_session()`, `optee_invoke_func()`, `optee_cancel_req()`, and `optee_close_session_helper()` marshal `optee_msg_arg` calls through backend-specific ops.
- Dependencies: generic TEE core, OP-TEE private ops (`to_msg_param`, `do_call_with_arg`, `from_msg_param`), shared-memory allocation, and ARM page attribute inspection for `optee_check_mem_type()`.
- Integration role: this is the common call path used by both OP-TEE ABIs once a `struct optee` instance is registered.
- Risks: correctness depends on coordinating cached arg buffers, session lists, and thread accounting; system-session reservation logic is subtle and can starve normal work if mishandled. Memory-type checks are architecture-specific and reject non-normal user mappings.
- Study notes: the best entry points are `optee_get_msg_arg()` for buffer lifecycle and `optee_cq_wait_init()`/`optee_cq_wait_final()` for secure-thread scheduling semantics.
