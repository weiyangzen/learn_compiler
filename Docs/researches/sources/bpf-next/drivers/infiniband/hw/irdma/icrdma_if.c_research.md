# Research: sources/bpf-next/drivers/infiniband/hw/irdma/icrdma_if.c

Source group: `group-001992-f070c0bc963d`
Grouped report: `Docs/researches/groups/group-001992-f070c0bc963d_research.md`

## `sources/bpf-next/drivers/infiniband/hw/irdma/icrdma_if.c`
- Purpose: generation-2/ice auxiliary-driver integration, including QoS extraction, TC-change preparation, reset handling, MSI-X allocation through ICE, probe/remove, and IIDC event processing.
- Important symbols: `icrdma_fill_qos_info()` translates ICE QoS into `irdma_l2params`; `icrdma_iidc_event_handler()` handles MTU/TC/critical-error events; `icrdma_probe()` allocates the device, initializes interrupts, runs shared HW init, and registers the IB device.
- Dependencies: uses `main.h` plus `<linux/net/intel/iidc_rdma_ice.h>` and ICE helper APIs like `ice_alloc_rdma_qvector()`, `ice_add_rdma_qset()`, `ice_rdma_request_reset()`.
- Integration role: this is the gen2 platform binding. It also supplies `register_qset` / `unregister_qset` callbacks used by shared QoS/work-scheduler logic.
- Risks/study notes: TC change handling suspends all QPs and waits on `suspend_wq`, so event ordering and timeout behavior matter. MSI-X allocation is best-effort and can shrink `rf->msix_count`, which directly changes CEQ topology later.
