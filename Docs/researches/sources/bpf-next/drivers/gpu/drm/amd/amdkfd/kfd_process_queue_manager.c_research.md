# Research: sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_process_queue_manager.c

Source group: `group-001372-9a2eba4bce53`
Grouped report: `Docs/researches/groups/group-001372-9a2eba4bce53_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdkfd/kfd_process_queue_manager.c`
- Purpose: per-process queue registry and orchestration layer on top of DQM; allocates queue IDs, creates/destroys queues, updates MQDs/properties, handles GWS assignment, and implements CRIU queue checkpoint/restore.
- Important symbols/configuration: `pqm_init`, `pqm_create_queue`, `pqm_destroy_queue`, `pqm_update_queue_properties`, `pqm_update_mqd`, `pqm_set_gws`, `kfd_process_dequeue_from_device`, `kfd_process_get_queue_info`, `kfd_criu_checkpoint_queues`, `kfd_criu_restore_queue`, `pqm_get_queue_checkpoint_info`.
- Dependencies: DQM ops, `queue` helpers, procfs helpers, AMDGPU reset/MES kernel-memory helpers, GWS process-binding helpers, CRIU private structs, and topology/IP-version checks.
- Integration role: translates process-level queue requests into device-level DQM actions while tracking queue IDs and process/device bookkeeping.
- Risks: queue-count limits vary by ASIC/debug mode (`127`, `255`, or half HQDs); queue creation and restore trust serialized MQD/control-stack sizes; GFX10+ CU masks are validated pairwise for WGP hardware; unregister/dequeue ordering is stateful and easy to break.
- Study notes: `pqm_create_queue` is the hub for normal queue bring-up, while the CRIU helpers define the serialized layout as `priv_data + mqd blob + ctl_stack blob`.
