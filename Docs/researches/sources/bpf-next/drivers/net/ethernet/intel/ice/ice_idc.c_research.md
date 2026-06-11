# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_idc.c

Source group: `group-002500-f03b743402d2`
Grouped report: `Docs/researches/groups/group-002500-f03b743402d2_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_idc.c`
- Purpose: inter-driver communication layer for the RDMA auxiliary device model. It creates/tears down the auxiliary device, brokers events to the RDMA driver, and exposes exported helpers for queue sets, filters, resets, and MSI-X vectors.
- Important symbols: `ice_send_event_to_aux()` safely calls the auxiliary driver's `event_handler` under `adev_mutex` and `device_lock`. `ice_init_rdma()` allocates `pf->cdev_info` plus `iidc_priv`, assigns an `aux_idx` via `ice_aux_id`, and marks ROCEv2 support. `ice_rdma_finalize_setup()` fills VSI/QoS-dependent data and plugs the aux device.
- Exported API: `ice_add_rdma_qset()`, `ice_del_rdma_qset()`, `ice_rdma_request_reset()`, `ice_rdma_update_vsi_filter()`, `ice_alloc_rdma_qvector()`, `ice_free_rdma_qvector()` are all `EXPORT_SYMBOL_GPL`, so they are intended for the RDMA side to call back into the netdev driver.
- Dependencies: auxiliary bus framework, IIDC RDMA structs from Intel kernel headers, IRQ allocator in `ice_irq.c`, and core scheduling/VSI/filter/reset helpers from the ICE driver.
- Integration role: bridge between the Ethernet PF and an external RDMA auxiliary driver instance named `"roce"` or `"iwarp"`.
- Risks: state spans multiple subsystems and locks; misordered teardown could race with aux driver callbacks. The code assumes RDMA enablement gates most operations. `ice_unplug_aux_dev()` assumes `pf->cdev_info` is still valid while deleting the aux device.
- Study notes: `ice_plug_aux_dev()` is where auxiliary device identity is formed (`adev->id = pf->aux_idx`, name from `rdma_protocol`). `ice_adev_release()` frees the container allocated for the aux device.
