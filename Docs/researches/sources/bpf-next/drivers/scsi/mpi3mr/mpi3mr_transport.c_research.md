# Research: sources/bpf-next/drivers/scsi/mpi3mr/mpi3mr_transport.c

Source group: `group-003239-bc1458120db7`
Grouped report: `Docs/researches/groups/group-003239-bc1458120db7_research.md`

## `sources/bpf-next/drivers/scsi/mpi3mr/mpi3mr_transport.c`
Purpose: SAS transport-layer glue for the `mpi3mr` driver. It translates MPI3 config/admin interactions into Linux SAS objects (`sas_phy`, `sas_port`, `sas_rphy`), exposes expanders/end devices, handles reset-time topology refresh, and provides SAS transport callbacks.

Important symbols/configuration: `mpi3mr_post_transport_req()` serializes transport/admin commands through `mrioc->transport_cmds`, waits on a completion, and faults the IOC on timeout. Discovery/topology management centers on `mpi3mr_sas_host_add()`, `mpi3mr_sas_host_refresh()`, `mpi3mr_sas_port_add()/remove()`, `mpi3mr_expander_add()/remove()/node_remove()`, and `mpi3mr_update_links()`. SMP helpers include `mpi3mr_report_manufacture()`, `mpi3mr_get_expander_phy_error_log()`, `mpi3mr_expander_phy_control()`, and `mpi3mr_transport_smp_handler()`. Exported transport ops are wired through `mpi3mr_transport_functions`.

Dependencies: Linux SAS transport APIs (`sas_phy_alloc/add`, `sas_port_alloc_num/add/delete`, `sas_end_device_alloc`, `sas_expander_alloc`, `sas_rphy_add`), BSG, DMA coherent/mapping APIs, list/spinlock/mutex/completion primitives, and many driver-private config helpers such as `mpi3mr_cfg_get_*`, `mpi3mr_admin_request_post()`, `mpi3mr_add_sg_single()`, and target/enclosure lookup/refcount helpers.

Integration role: this file is the runtime bridge between firmware-discovered SAS topology and upper Linux SCSI/SAS transport state. It is invoked on target reporting/removal, device events, and controller reset recovery, and it also implements user-facing SMP passthrough and phy maintenance operations.

Risks: topology mutation is highly stateful and lock-sensitive (`sas_node_lock`, `tgtdev_lock`, `transport_cmds.mutex`), so ordering bugs or refcount mistakes would be hard to debug. Several failure paths only log and continue; visible examples include `sas_rphy_add()` failure in `mpi3mr_sas_port_add()` not aborting object setup, and unchecked allocation results for `sas_port_alloc_num()`/`sas_end_device_alloc()`/`sas_expander_alloc()`. The single shared `transport_cmds` slot is a serialization bottleneck and returns generic failures when busy. SMP/BSG paths subtract 4 bytes from mapped payload lengths without local validation in this file.

Study notes: the file’s core model is `sas_node` -> `sas_port` -> `sas_phy`, keyed by SAS address plus `hba_port`. Reset handling is incremental rather than rebuild-from-scratch: `mpi3mr_refresh_sas_ports()` reconciles phy masks/port IDs, while `mpi3mr_refresh_expanders()` marks existing expanders non-responding, re-discovers live ones, then removes stale nodes. `mpi3mr_get_sas_negotiated_logical_linkrate()` shows the preferred data source order: cached `DevicePage0`, then expander phy page, then HBA phy page.
