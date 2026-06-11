# Research: sources/bpf-next/drivers/media/cec/core/cec-core.c

Source group: `group-002099-52ceee007d3e`
Grouped report: `Docs/researches/groups/group-002099-52ceee007d3e_research.md`

## `sources/bpf-next/drivers/media/cec/core/cec-core.c`
- Purpose: subsystem bootstrap and adapter/devnode lifecycle management.
- Important symbols: `cec_allocate_adapter`, `cec_register_adapter`, `cec_unregister_adapter`, `cec_delete_adapter`, `cec_devnode_register`, `cec_devnode_unregister`, module params `cec_debug` and `debug_phys_addr`, plus init/exit hooks creating the CEC bus and chrdev region.
- Dependencies/integration: bridges adapter objects to Linux device/core infrastructure, RC subsystem registration, debugfs, notifier teardown, and the `cec_thread_func` worker from `cec-adap.c`.
- Risks: split lifetime between adapter allocation, devnode registration, and release callback is subtle; unregister path forcibly invalidates physical/logical addresses and disables hardware through the normal adapter API.
- Study notes: this is the ownership hub. Successful `cec_register_adapter()` changes cleanup expectations: callers should unregister, not directly delete.
