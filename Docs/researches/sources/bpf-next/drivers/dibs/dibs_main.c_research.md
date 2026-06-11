# Research: sources/bpf-next/drivers/dibs/dibs_main.c

Source group: `group-001257-bc1bc40d1902`
Grouped report: `Docs/researches/groups/group-001257-bc1bc40d1902_research.md`

## `sources/bpf-next/drivers/dibs/dibs_main.c`
- Purpose: implements the DIBS class core: client registration, device registration, sysfs exposure, and module/class lifetime.
- Key symbols/config: `dibs_class`, global `clients[MAX_DIBS_CLIENTS]`, `max_client`, `dibs_dev_list`, exported APIs `dibs_register_client`, `dibs_unregister_client`, `dibs_dev_alloc`, `dibs_dev_add`, `dibs_dev_del`.
- Dependencies/integration: integrates `struct dibs_client` with every registered `struct dibs_dev`; creates sysfs attributes `gid` and `fabric_id`; calls `dibs_loopback_init/exit()` during init/exit.
- Risks/study notes: locking is split between `dibs_dev_list.mutex`, `clients_lock`, and per-device `spinlock_t`. `dibs_unregister_client()` refuses removal if any device slot in `dmb_clientid_arr` is still owned by that client. `dibs_dev_alloc()` only initializes the device shell; `dibs_dev_add()` allocates the client-ID array and attaches existing clients. Study the add/remove ordering because client callbacks run while global lists are being updated.
