# Research: sources/bpf-next/drivers/scsi/smartpqi/Makefile

Source group: `group-003278-4690b217f117`
Grouped report: `Docs/researches/groups/group-003278-4690b217f117_research.md`

## `sources/bpf-next/drivers/scsi/smartpqi/Makefile`
Purpose: build aggregation for the smartpqi driver.

Important symbols/configuration: `obj-$(CONFIG_SCSI_SMARTPQI) += smartpqi.o` and `smartpqi-objs := smartpqi_init.o smartpqi_sis.o smartpqi_sas_transport.o`.

Dependencies/integration: ties the Kconfig symbol to a composite module split across initialization/core, SIS-mode transition logic, and SAS transport support.

Risks/study notes: object ordering is explicit and matters if init-time symbol references or section placement assumptions exist. This file is also the quickest map of the driver’s source partitioning.
