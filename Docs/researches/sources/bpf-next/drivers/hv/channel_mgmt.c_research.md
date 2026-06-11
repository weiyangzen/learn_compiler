# Research: sources/bpf-next/drivers/hv/channel_mgmt.c

Source group: `group-001875-a2685a2a76a1`
Grouped report: `Docs/researches/groups/group-001875-a2685a2a76a1_research.md`

## `sources/bpf-next/drivers/hv/channel_mgmt.c`
- Purpose: core VMBus channel lifecycle manager for offer, rescind, open-result dispatch, unload, and driver/device binding; also exports the static `vmbus_devs[]` GUID-to-device table and `vmbus_prep_negotiate_resp()` helper used by multiple Hyper-V services.
- Key symbols/config: `vmbus_devs[]` and `vmbus_unsupported_devs[]`; `hv_get_dev_type()`, `vmbus_process_offer()`, `vmbus_add_channel_work()`, `hv_process_channel_removal()`, `init_vp_index()`; `channel_message_table[]` maps protocol message types to handlers; isolation/confidential checks in `vmbus_is_valid_offer()` and `vmbus_onoffer()`.
- Dependencies/integration/risk/study notes: tightly coupled to `vmbus_connection`, `hv_context.hv_numa_map`, workqueues, tasklets, and device-core helpers from `hyperv_vmbus.h`; concurrency is the main risk area, especially offer vs rescind ordering, hibernation resume relid remap, `probe_done`/`offer_in_progress` waits, and CPU-affinity assignment for perf channels.
