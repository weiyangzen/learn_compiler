# Research: sources/bpf-next/drivers/scsi/libsas/sas_expander.c

Source group: `group-003218-c25f33eab426`
Grouped report: `Docs/researches/groups/group-003218-c25f33eab426_research.md`

## `sources/bpf-next/drivers/scsi/libsas/sas_expander.c`
- Purpose: SMP-driven expander discovery, topology validation, routing-table programming, hotplug revalidation, and SMP BSG handling for expander devices.
- Important symbols:
  - SMP transport core: `smp_execute_task_sg()`, `smp_execute_task()`, request/response alloc helpers.
  - Discovery primitives: `sas_ex_general()`, `sas_ex_manuf_info()`, `sas_ex_phy_discover()`, `sas_set_ex_phy()`, `sas_expander_discover()`.
  - Child discovery: `sas_ex_discover_end_dev()`, `sas_ex_discover_expander()`, `sas_ex_discover_devices()`, `sas_discover_root_expander()`.
  - Routing control: `sas_configure_present()`, `sas_configure_set()`, `sas_configure_phy()`, `sas_configure_parent()`, `sas_configure_routing()`, `sas_disable_routing()`.
  - Topology checks: subtractive boundary checks, EEDS checks, edge/fanout parent topology validation.
  - Revalidation/hotplug: `sas_find_bcast_dev()`, `sas_find_bcast_phy()`, `sas_rediscover()`, `sas_ex_revalidate_domain()`.
  - Host-facing helpers: `sas_smp_get_phy_events()`, `sas_get_report_phy_sata()`, `sas_get_phy_attached_dev()`, `sas_find_attached_phy_id()`, `sas_smp_handler()`.
- Dependencies/integration:
  - Drives `domain_device` creation/removal in concert with `sas_discover.c`.
  - Invokes SATA helper paths for STP/SATA-attached children.
  - Depends on LLD execute/abort task callbacks and transport-class phy/rphy objects.
- Risks:
  - Topology/routing correctness is complex; mis-programming route tables or mishandling wide ports can corrupt discovery state.
  - SMP command retries/timeouts are conservative but synchronous; bad hardware can stall discovery paths.
  - Revalidation logic treats some device-type transitions as flutter rather than true change, especially around `SAS_SATA_PENDING`.
- Study notes:
  - This is the core of SAS fabric traversal.
  - `ex->children`, `ex->ex_phy[]`, and per-port discovery state are the key structures to track while reading.
  - Routing programming is recursive upward through parents, not local-only.
