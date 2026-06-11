# Research: sources/bpf-next/drivers/scsi/smartpqi/smartpqi_sas_transport.c

Source group: `group-003279-e447ae7003c9`
Grouped report: `Docs/researches/groups/group-003279-e447ae7003c9_research.md`

## `sources/bpf-next/drivers/scsi/smartpqi/smartpqi_sas_transport.c`
- Purpose: implements the SmartPQI SAS transport glue for libsas/scsi_transport_sas: SAS host/node/port/phy object lifecycle, SAS rphy creation for discovered devices, enclosure/bay lookup, and SMP passthrough via BSG.
- Important symbols/deps: `pqi_alloc_sas_node/port/phy`, `pqi_add_sas_host`, `pqi_add_sas_device`, `pqi_find_device_by_sas_rphy`, `pqi_sas_smp_handler`, and exported `pqi_sas_transport_functions`; depends on SAS core alloc/add/delete APIs, `ctrl_info->scsi_device_list`, and SmartPQI device metadata such as `device_type`, `wwid`, `box_index`, and `phys_connector`.
- Risks/study notes: many PHY ops are stubs returning success or `-EINVAL`, so transport support is intentionally partial; `pqi_sas_smp_handler()` allocates `smp_buf` but never visibly frees it; `pqi_build_csmi_smp_passthru_buffer()` copies request data using `job->reply_payload.sg_cnt`, which is worth verifying against intended request SG usage; `pqi_free_sas_port()` has no visible explicit `rphy` teardown, so rphy lifetime should be checked in surrounding code.
