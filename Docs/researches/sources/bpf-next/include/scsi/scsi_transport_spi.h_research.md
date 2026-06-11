# Research: sources/bpf-next/include/scsi/scsi_transport_spi.h

Source group: `group-003845-a192675cbf94`
Grouped report: `Docs/researches/groups/group-003845-a192675cbf94_research.md`

## `sources/bpf-next/include/scsi/scsi_transport_spi.h`
Purpose: parallel SCSI transport class attributes and negotiation callback API. Important symbols are `struct spi_transport_attrs`, `spi_host_attrs`, `enum spi_signal_type`, accessor macros over `starget_data`, and `spi_function_template` callbacks for period/offset/width/IU/DT/QAS and related options. Dependencies are transport_class, mutexes, and SCSI host/target types. Integration role: provides sysfs-visible SPI negotiation state plus helpers for populating negotiation messages and scheduling domain validation. Risks/study notes: many fields are transport-private but stored in public extension memory; domain-validation flags and `dv_mutex` imply nontrivial internal state; message population helpers are low-level protocol-building interfaces that are likely wire-sensitive.
