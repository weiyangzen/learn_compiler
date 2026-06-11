# Research: sources/bpf-next/drivers/infiniband/hw/irdma/i40iw_if.c

Source group: `group-001992-f070c0bc963d`
Grouped report: `Docs/researches/groups/group-001992-f070c0bc963d_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/i40iw_if.c`
- Purpose: generation-1 LAN-client integration with the `i40e` auxiliary/client interface: open/close the RDMA function, propagate L2 changes, and request resets through the LAN driver.
- Important symbols: `i40iw_open()` allocates `irdma_device`/`irdma_pci_f`, fills gen1 identity, runs `irdma_ctrl_init_hw()` then `irdma_rt_init_hw()`, and registers the IB device; `i40iw_close()` unregisters on shutdown/reset; `i40iw_l2param_change()` forwards MTU updates.
- Dependencies: depends on `main.h`, `i40iw_hw.h`, and `<linux/net/intel/i40e_client.h>`; calls shared init/teardown and IB registration helpers.
- Integration role: this is the gen1 entrypoint that binds the generic irdma stack to the i40e LAN driver's device model.
- Risks/study notes: resource unwind is conventional but manual. `i40iw_open()` sets `rf` only after `i40iw_fill_device_info()` populates `iwdev->rf`; reviewing that indirection is useful when tracing ownership. QoS handling only infers `dcb_vlan_mode` by comparing qset handles, so semantics come from the LAN interface contract.
