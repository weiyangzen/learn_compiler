# Research: sources/bpf-next/drivers/scsi/smartpqi/smartpqi.h

Source group: `group-003278-4690b217f117`
Grouped report: `Docs/researches/groups/group-003278-4690b217f117_research.md`

## `sources/bpf-next/drivers/scsi/smartpqi/smartpqi.h`
Purpose: central ABI and driver-state header for `smartpqi`, defining controller register layouts, PQI/CISS/BMIC wire formats, queue structures, device/controller runtime state, feature flags, limits, and cross-file function prototypes.

Important symbols/configuration: hardware-facing packed structs include `pqi_device_registers`, `pqi_ctrl_registers`, admin/IO IU structs, event/task-management/vendor request/response structs, config-table sections, RAID map structs, and BMIC identify/feature payloads. Runtime state is centered on `pqi_ctrl_info`, `pqi_scsi_dev`, `pqi_queue_group`, `pqi_admin_queues`, `pqi_event_queue`, and `pqi_io_request`. Key constants cover queue sizes/alignment, IU types, firmware features, reset actions, transfer limits, RAID bypass limits, and device classification.

Dependencies/integration: includes Linux SCSI host APIs, BSG support, SAS transport types, and endian/MMIO helpers. It is the shared contract for at least `smartpqi_init.c`, `smartpqi_sis.c`, and `smartpqi_sas_transport.c`, and bridges driver code to the controller’s PQI and vendor-specific firmware interfaces.

Risks: this header is ABI-sensitive. `#pragma pack(1)`, bitfields, flexible arrays, endian-tagged integer types, and register-layout comments all mean accidental field reordering or type changes would break firmware communication. The many manifest constants encode hardware/firmware limits; changing them without matching controller behavior risks queue corruption, reset failures, or bad DMA/IU formatting.

Study notes: read it in layers. First, registers and queue memory alignment; second, admin/request/response IU formats; third, config-table and feature discovery; fourth, device and RAID-map modeling; finally, controller-runtime structs (`pqi_ctrl_info`) and exported helper prototypes. `shost_to_hba()` is the key bridge from SCSI midlayer objects back into the driver’s controller state.
