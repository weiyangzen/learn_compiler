# Research: sources/bpf-next/drivers/scsi/device_handler/Kconfig

Source group: `group-003195-9e6c64c68e60`
Grouped report: `Docs/researches/groups/group-003195-9e6c64c68e60_research.md`

## `sources/bpf-next/drivers/scsi/device_handler/Kconfig`
- Purpose: Kconfig menu for optional SCSI device handlers used mainly by multipath/failover setups.
- Important symbols: top-level `SCSI_DH`; per-handler tristates `SCSI_DH_RDAC`, `SCSI_DH_HP_SW`, `SCSI_DH_EMC`, `SCSI_DH_ALUA`.
- Dependencies: all handlers depend on `SCSI_DH && SCSI`.
- Integration role: controls whether the device-handler modules under `drivers/scsi/device_handler/` are built and available for registration with the SCSI device-handler framework.
- Risks: no default enablement; systems relying on array-specific failover need explicit config selection.
- Study notes: this file is purely build/config gating; behavior lives in the corresponding `.c` modules.
