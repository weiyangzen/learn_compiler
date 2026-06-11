# Research: sources/bpf-next/drivers/scsi/libsas/sas_discover.c

Source group: `group-003218-c25f33eab426`
Grouped report: `Docs/researches/groups/group-003218-c25f33eab426_research.md`

## `sources/bpf-next/drivers/scsi/libsas/sas_discover.c`
- Purpose: top-level SAS domain discovery, probe, suspend/resume, unregister, and revalidation orchestration around `domain_device` and `asd_sas_port`.
- Important symbols:
  - Device initialization: `sas_init_dev()`.
  - Root-port discovery: `sas_get_port_device()` decodes SATA FIS vs SAS identify frame, allocates rphys, initializes port device state.
  - LLD notification bridge: `sas_notify_lldd_dev_found()`, `sas_notify_lldd_dev_gone()`.
  - Probe pipeline: `sas_probe_devices()`, `sas_discover_domain()`, `sas_revalidate_domain()`.
  - Removal/lifetime: `sas_unregister_dev()`, `sas_unregister_domain_devices()`, `sas_destruct_devices()`, `sas_destruct_ports()`, `sas_free_device()`.
  - Suspend/resume workers: `sas_suspend_devices()`, `sas_resume_devices()`.
  - Event wiring: `sas_discover_event()`, `sas_init_disc()`.
- Dependencies/integration:
  - Delegates SATA specifics to `sas_ata_*` and expander-specific traversal to `sas_*expander*`.
  - Uses workqueues and per-port discovery event state defined in `sas_event.c`/internal headers.
  - Interacts with transport-class rphy objects and LLD callbacks.
- Risks:
  - Device/rphy lifetime is reference-counted across multiple lists (`dev_list`, `disco_list`, `destroy_list`); ordering errors can leak or UAF.
  - Discovery must bail on connection errors quickly; code relies on downstream helpers honoring that.
  - Hot-remove handling actively aborts inflight SCSI requests for gone devices to avoid long user-visible timeouts.
- Study notes:
  - This file is the orchestration layer above the expander and SATA helpers.
  - `disco_list` contains devices not yet fully surfaced; `dev_list` contains domain members visible to later phases.
