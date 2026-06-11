# Research: sources/bpf-next/drivers/scsi/libsas/sas_port.c

Source group: `group-003219-f24d7c81355f`
Grouped report: `Docs/researches/groups/group-003219-f24d7c81355f_research.md`

## `sources/bpf-next/drivers/scsi/libsas/sas_port.c`
Purpose: SAS port formation/deformation logic, wide-port grouping, and port-event handling.

Important symbols/configuration:
- `phy_is_wideport_member()`: tests whether a PHY belongs to a port by attached SAS address and optionally local SAS address if `sas_ha->strict_wide_ports` is set.
- `sas_resume_port()`: LLDD notification on port re-formation, clears `port->suspended`, revalidates all existing devices, resets expander change counts, and queues `DISCE_RESUME`.
- `sas_form_port_add_phy()`: attaches a PHY to a port, updates masks/counts/identify info, and initializes or widens aggregate link properties.
- `sas_form_port()`: main attach path. Reuses an existing wide port or first free port slot, allocates transport `sas_port` lazily, notifies LLDD, kicks discovery, and forces expander revalidation after initial discovery.
- `sas_deform_port()`: inverse operation. Removes device topology, deletes transport port or PHY membership, updates masks/counts, notifies LLDD, and queues expander revalidation if members remain.
- Port event workers: `sas_porte_bytes_dmaed()`, `sas_porte_broadcast_rcvd()`, `sas_porte_link_reset_err()`, `sas_porte_timer_event()`, `sas_porte_hard_reset()`.
- Registration: `sas_init_port()`, `sas_register_ports()`, `sas_unregister_ports()`.
- `sas_port_event_fns[PORT_NUM_EVENTS]`: indexed event dispatch table.

Dependencies:
- Discovery layer: `sas_discover_event()`, `sas_unregister_domain_devices()`, `sas_destruct_devices()`, `sas_notify_lldd_dev_found()`.
- Transport APIs: `sas_port_alloc()`, `sas_port_add()`, `sas_port_add_phy()`, `sas_port_delete_phy()`, `sas_port_delete()`.
- Internal locking with `phy_port_lock`, per-port `phy_list_lock`, and `dev_list_lock`.

Integration role:
- This file converts raw link/attach information into transport ports and domain-discovery triggers. It is the topology assembly point between PHY events and device discovery.

Risks:
- `sas_form_port()` flushes `disco_q` synchronously; this simplifies ordering but can amplify latency under event storms.
- Several paths depend on address equality via raw `memcmp` or `u64` zero checks on address buffers.
- Port destruction and revalidation mix topology changes with LLDD callbacks, so lock/ordering assumptions are important.

Study notes:
- Wide-port behavior is driven entirely by address matching plus `strict_wide_ports`.
- Port lifecycle here directly feeds device enumeration/revalidation, so it is useful to trace `DISCE_DISCOVER_DOMAIN` and `DISCE_REVALIDATE_DOMAIN` into discovery code not shown.
