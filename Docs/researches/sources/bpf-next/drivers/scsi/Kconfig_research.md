# Research: sources/bpf-next/drivers/scsi/Kconfig

Source group: `group-003168-0f698b9c9096`
Grouped report: `Docs/researches/groups/group-003168-0f698b9c9096_research.md`

## `sources/bpf-next/drivers/scsi/Kconfig`

Purpose: defines the SCSI subsystem’s build-time configuration tree, from core mid-layer support through transport classes and low-level host drivers.

Important symbols/configuration:
- Core enablement: `SCSI_MOD`, `SCSI_COMMON`, `SCSI`, `SCSI_DMA`, `SCSI_PROC_FS`, `SCSI_SCAN_ASYNC`, `SCSI_LOGGING`.
- Peripheral drivers: `BLK_DEV_SD`, `CHR_DEV_ST`, `BLK_DEV_SR`, `CHR_DEV_SG`, `CHR_DEV_SCH`, `SCSI_ENCLOSURE`.
- Transport classes: `SCSI_SPI_ATTRS`, `SCSI_FC_ATTRS`, `SCSI_ISCSI_ATTRS`, `SCSI_SAS_ATTRS`, `SCSI_SRP_ATTRS`.
- Low-level driver gate: `menuconfig SCSI_LOWLEVEL`.
- Relevant to FlashPoint/BusLogic: `SCSI_BUSLOGIC` is `tristate` on `SCSI && PCI && HAS_IOPORT`; `SCSI_FLASHPOINT` is a subordinate `bool` depending on `SCSI_BUSLOGIC && PCI && HAS_IOPORT`.

Dependencies/integration role:
- Encodes selection relationships used by the build system, e.g. `SCSI` selects `SCSI_COMMON`, `SG_POOL`, `SCSI_DMA if HAS_DMA`.
- Pulls in nested driver menus via `source "drivers/scsi/.../Kconfig"`.
- Documents a platform constraint for FlashPoint support: “only available for 32-bit x86 configurations,” even though that restriction is stated in help text rather than an explicit `depends on X86 && !64BIT` here.

Risks:
- Some constraints are documentary rather than enforced in dependency logic; FlashPoint’s 32-bit limitation is an example.
- `SCSI_FLASHPOINT` is `bool`, not `tristate`, so it is compiled into `BusLogic` rather than independently modularized.
- The large dependency graph means symbol selection order matters; incorrect assumptions in help text can drift from actual build constraints.

Study notes:
- For this subset, trace `SCSI_BUSLOGIC` -> `SCSI_FLASHPOINT` first.
- Separate “core subsystem” options from “transport attributes” and “low-level drivers”; the file is mostly build topology, not implementation policy.
- Help text often captures non-obvious ABI/platform assumptions that the C sources rely on.
