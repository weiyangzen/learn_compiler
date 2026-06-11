# Research: sources/bpf-next/drivers/target/target_core_hba.c

Source group: `group-003357-65d2172a94d0`
Grouped report: `Docs/researches/groups/group-003357-65d2172a94d0_research.md`

## `sources/bpf-next/drivers/target/target_core_hba.c`
- Purpose: generic backend registry and HBA allocation/destruction.
- Important symbols: global `backend_list` under `backend_mutex`; global `hba_list` under `hba_lock`; `transport_backend_register()` / `target_backend_unregister()` manage backend plugins; `core_alloc_hba()` resolves a backend by name, gets its module reference, calls `attach_hba()`, and publishes the HBA; `core_delete_hba()` tears it down; `target_sense_desc_format()` picks sense format based on exported block count.
- Dependencies/configuration: relies on `target_backend_ops`, module refcounting, `target_setup_backend_cits()`, and backend-provided `attach_hba`/`detach_hba`.
- Integration role: this is the common entrypoint for storage backends like FILEIO and IBLOCK. It creates the backend-specific HBA objects that later host `se_device` instances.
- Risks: backend lookup returns with a module reference already taken; any new failure path in `core_alloc_hba()` must preserve matching `module_put()`. `target_backend_unregister()` uses `rcu_barrier()` before freeing the backend wrapper, which matters because backend `free_device()` implementations may defer frees via RCU.
- Study notes: duplicate backend names are rejected at registration time; HBA IDs and backend list membership are separate from `hba_index`, which comes from `scsi_get_new_index()`.
