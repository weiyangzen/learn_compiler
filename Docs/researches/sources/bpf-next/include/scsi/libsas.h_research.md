# Research: sources/bpf-next/include/scsi/libsas.h

Source group: `group-003845-a192675cbf94`
Grouped report: `Docs/researches/groups/group-003845-a192675cbf94_research.md`

## `sources/bpf-next/include/scsi/libsas.h`
Purpose: libsas host-side core declarations for SAS discovery, topology, task execution, EH, and LLDD callbacks. Important symbols include topology/event enums, `struct domain_device`, `expander_device`, `asd_sas_phy`, `asd_sas_port`, `sas_ha_struct`, `sas_task` plus ATA/SMP/SSP/TMF task variants, and the `sas_domain_function_template` LLDD callback table. Dependencies span SAS protocol definitions, libata, SCSI core objects, transport SAS class types, workqueues, timers, and scatterlists. Integration role: this header is the main contract between libsas core and SAS LLDDs for discovery notifications, PHY/port management, task execution, TMFs, GPIO, and transport attachment through `sas_domain_attach_transport()`. Risks/study notes: the file documents ownership boundaries carefully (many fields are “class:RO, driver:R/W”); several state flags and lists (`dev_list`, `disco_list`, `destroy_list`, EH queues) are concurrently manipulated; the `LIBSAS_SHT_BASE*` macros materially shape SCSI host template wiring.
