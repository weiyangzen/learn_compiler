# Research: sources/bpf-next/drivers/tee/amdtee/call.c

Source group: `group-003360-44bf9d4a414e`
Grouped report: `Docs/researches/groups/group-003360-44bf9d4a414e_research.md`

## `sources/bpf-next/drivers/tee/amdtee/call.c`
- Purpose: marshals Linux TEE operations into AMD PSP/TEE firmware commands and tracks TA refcounts globally.
- Important symbols/config: `tee_params_to_amd_params()` and `amd_params_to_tee_params()` convert parameter formats; `handle_load_ta()`, `handle_open_session()`, `handle_invoke_cmd()`, `handle_map_shmem()` wrap `psp_tee_process_cmd()` calls; global `ta_list` with `ta_refcount_mutex` prevents unloading a TA still referenced by contexts/sessions.
- Dependencies: PSP TEE command interface, AMD ABI structs, Linux TEE ioctl argument structs, and shared-memory buffer ID lookup.
- Integration role: this is the low-level firmware RPC layer below the generic TEE device ops in `core.c`.
- Risks: assumes memrefs map to stable `buf_id`s and that addresses/sizes are page-aligned for mapping/loading; error translation is partial, with many firmware failures mapped to generic communication or busy conditions. TA refcounting is global, so correctness depends on every open/close/unload path balancing calls.
- Study notes: parameter conversion is intentionally limited to four params and ignores `value.c`. Follow `handle_load_ta()` for the TA lifetime model: load, refcount, possibly unload on bookkeeping failure.
