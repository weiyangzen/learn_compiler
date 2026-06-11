# Research: sources/bpf-next/include/linux/tee_drv.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/tee_drv.h`
- Purpose: TEE subsystem API exposed to TEE client drivers and generic callers.
- Important symbols: `struct tee_context`, `tee_shm`, `tee_param` and its unioned subtypes, shm allocation/registration/query APIs, client context/session/invoke/cancel APIs, `struct tee_client_device`, `tee_client_driver`, registration helpers/macros.
- Dependencies: driver core, kref/refcount, mod_devicetable, public `tee.h`.
- Integration role: client drivers use this layer to locate a TEE, open contexts/sessions, pass parameters/shared memory, and bind tee-backed devices on `tee_bus_type`.
- Risks/study notes: `tee_context.releasing` exists specifically to break circular dependencies during shm release, signaling nontrivial lifetime rules; `tee_param` is a tagged union driven by `attr`, so type mismatches are a common study target.
