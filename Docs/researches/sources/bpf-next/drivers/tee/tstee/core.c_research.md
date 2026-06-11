# Research: sources/bpf-next/drivers/tee/tstee/core.c

Source group: `group-003362-ab2795c5af7f`
Grouped report: `Docs/researches/groups/group-003362-ab2795c5af7f_research.md`

## `sources/bpf-next/drivers/tee/tstee/core.c`
- Purpose: Arm Trusted Services TEE driver over FF-A direct messaging, with session tracking, service discovery, invoke path, FF-A shared-memory handoff, and registration as a generic TEE device.
- Important symbols: FF-A direct arg helpers, `tstee_open()/release()`, `tstee_open_session()/close_session()`, `tstee_invoke_func()`, `tstee_shm_register()/unregister()`, `tstee_check_rpc_compatible()`, `tstee_probe()/remove()`, `tstee_ops`, `tstee_desc`.
- Dependencies/integration: depends on FF-A device ops (`sync_send_receive`, `memory_share`, `memory_reclaim`), generic TEE core registration, a dynamic SHM pool built on `tee_dyn_shm_alloc_helper()`, and the ABI constants in `tstee_private.h`.
- Risks/study notes: invoke ABI is narrow and implicit here: `param[0].u.value.a/b` are treated as `shm_id` and request length with no local attr/arity validation; service compatibility is gated only by protocol version check; the driver implements pool-backed sharing but does not advertise generic `shm_register` ops in `tstee_ops`, so only the paths wired through its internal pool are obviously supported from this file.
