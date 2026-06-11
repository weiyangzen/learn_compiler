# Research: sources/bpf-next/drivers/scsi/qla2xxx/Kconfig

Source group: `group-003257-59a9d7d6a3ff`
Grouped report: `Docs/researches/groups/group-003257-59a9d7d6a3ff_research.md`

## `sources/bpf-next/drivers/scsi/qla2xxx/Kconfig`
Purpose: build-time configuration for the Fibre Channel `qla2xxx` stack and optional target-mode fabric module.

Important symbols/configuration: `SCSI_QLA_FC` enables the main PCI/PCIe FC HBA driver and selects `FW_LOADER` and `BTREE`; `TCM_QLA2XXX` enables target-core integration for 24xx+ HBAs; `TCM_QLA2XXX_DEBUG` adds debug/jammer support when target mode is enabled.

Dependencies/integration: depends on `PCI`, `HAS_IOPORT`, `SCSI`, `SCSI_FC_ATTRS`; target mode additionally depends on `TARGET_CORE` and `LIBFC`. Help text documents firmware filenames expected from `linux-firmware`.

Risks/study notes: firmware loading is an external runtime dependency; `depends on NVME_FC || !NVME_FC` is effectively always true and mainly avoids Kconfig select/dependency friction rather than gating behavior.
