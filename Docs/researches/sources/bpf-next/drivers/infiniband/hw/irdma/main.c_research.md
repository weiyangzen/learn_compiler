# Research: sources/bpf-next/drivers/infiniband/hw/irdma/main.c

Source group: `group-001992-f070c0bc963d`
Grouped report: `Docs/researches/groups/group-001992-f070c0bc963d_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/main.c`
- Purpose: module entry/exit, notifier registration, and generation-3 vport auxiliary-driver support layered on top of the core RDMA function.
- Important symbols: `irdma_register_notifiers()` / `irdma_unregister_notifiers()` hook IPv4/IPv6/netdevice events; `ig3rdma_vport_probe()` creates an `irdma_device` for a vport and runs runtime init only; `irdma_init_module()` registers the gen1/gen2/gen3 auxiliary drivers.
- Dependencies: uses `main.h` and `<linux/net/intel/iidc_rdma_idpf.h>`; references auxiliary driver objects declared in other files.
- Integration role: top-level module orchestrator and the missing half of gen3 device composition, where core control state comes from `ig3rdma_if.c` and per-vport runtime state comes from this file.
- Risks/study notes: `irdma_exit_module()` unregisters drivers in a different order than registration but still covers all of them. `irdma_log_invalid_mtu()` has a visible `"\\n"` in the IPv6 warning string, suggesting an escaped newline typo in log output.
