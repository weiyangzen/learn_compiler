# Research: sources/bpf-next/drivers/scsi/mpt3sas/Makefile

Source group: `group-003239-bc1458120db7`
Grouped report: `Docs/researches/groups/group-003239-bc1458120db7_research.md`

## `sources/bpf-next/drivers/scsi/mpt3sas/Makefile`
Purpose: build recipe for the `mpt3sas` driver.

Important symbols/configuration: `obj-$(CONFIG_SCSI_MPT3SAS) += mpt3sas.o` creates the aggregate module/object when the Kconfig symbol is enabled. `mpt3sas-y` lists the linked translation units: `mpt3sas_base.o`, `mpt3sas_config.o`, `mpt3sas_scsih.o`, `mpt3sas_transport.o`, `mpt3sas_ctl.o`, `mpt3sas_trigger_diag.o`, `mpt3sas_warpdrive.o`, and `mpt3sas_debugfs.o`.

Dependencies: directly tied to `CONFIG_SCSI_MPT3SAS`; otherwise standard kbuild composite-object behavior.

Integration role: this is the composition point showing that transport, config, control, diagnostics, and debugfs are all part of one driver object rather than separate modules.

Risks: no visible per-feature conditionals here, so enabling `SCSI_MPT3SAS` pulls in the full listed object set. Object order can matter for symbol resolution only indirectly, but the main implication is tight coupling inside one module.

Study notes: this file is useful as a quick subsystem map of the driver’s source layout.
