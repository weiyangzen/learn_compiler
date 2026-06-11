# Research: sources/bpf-next/drivers/tee/amdtee/core.c

Source group: `group-003360-44bf9d4a414e`
Grouped report: `Docs/researches/groups/group-003360-44bf9d4a414e_research.md`

## `sources/bpf-next/drivers/tee/amdtee/core.c`
- Purpose: registers the AMDTEE client device with the generic TEE subsystem and implements context/session/shared-memory operations.
- Important symbols/config: `amdtee_open()` allocates per-context lists; `amdtee_open_session()` loads TA firmware from `/amdtee/<uuid>.bin`, allocates/finds an `amdtee_session`, opens a secure session, and assigns a bitmap slot; `amdtee_map_shmem()` / `amdtee_unmap_shmem()` coordinate buffer mapping; `amdtee_driver_init()` checks PSP TEE presence, configures SHM pool, allocates/registers `tee_device`.
- Dependencies: generic TEE core, firmware loading, PSP TEE status/process interfaces, and helpers from `call.c`/`shm_pool.c`.
- Integration role: this is the Linux-facing provider implementation that turns userspace/client TEE IOCTLs into firmware operations.
- Risks: `free_pages((u64)ta, ...)` in `amdtee_open_session()` assumes `ta`/`ta_size` were initialized by `copy_ta_binary()`, so early error handling deserves scrutiny; session-list and session-bitmap updates rely on separate mutex/spinlock layers; only one provider instance is tracked via global `drv_data`.
- Study notes: the session model is two-level: context-local `amdtee_session` per TA plus bitmap slots for logical sessions. The firmware blob naming scheme in `copy_ta_binary()` is operationally important.
