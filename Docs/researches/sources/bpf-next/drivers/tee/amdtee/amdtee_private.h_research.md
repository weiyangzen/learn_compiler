# Research: sources/bpf-next/drivers/tee/amdtee/amdtee_private.h

Source group: `group-003360-44bf9d4a414e`
Grouped report: `Docs/researches/groups/group-003360-44bf9d4a414e_research.md`

## `sources/bpf-next/drivers/tee/amdtee/amdtee_private.h`
- Purpose: internal AMDTEE state and helper declarations.
- Important symbols/config: `struct amdtee`, `amdtee_context_data`, `amdtee_session`, `amdtee_shm_data`, `amdtee_ta_data`; session IDs encode TA handle in low 16 bits and session index in high 16 bits via `set_session_id()`, `get_ta_handle()`, `get_session_index()`.
- Dependencies: TEE core APIs, mutex/spinlock/kref, and the firmware ABI header.
- Integration role: defines per-driver, per-context, per-session, and per-shared-memory bookkeeping used by `core.c`, `call.c`, and `shm_pool.c`.
- Risks: the bit-packed session ID format limits TA handle/session index ranges; session and SHM lists are protected by different locks, so callers must respect the intended lock domains.
- Study notes: the `amdtee_session` object is per-TA-within-context, not per-open-session; multiple logical sessions reuse one TA record and bitmap.
