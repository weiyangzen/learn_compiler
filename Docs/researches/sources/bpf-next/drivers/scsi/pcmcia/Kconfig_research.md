# Research: sources/bpf-next/drivers/scsi/pcmcia/Kconfig

Source group: `group-003249-2d78470b38af`
Grouped report: `Docs/researches/groups/group-003249-2d78470b38af_research.md`

## `sources/bpf-next/drivers/scsi/pcmcia/Kconfig`
- **Purpose:** Kconfig menu for low-level PCMCIA SCSI adapters.
- **Important symbols/config:** `SCSI_LOWLEVEL_PCMCIA` gates the submenu; per-driver symbols include `PCMCIA_AHA152X`, `PCMCIA_FDOMAIN`, `PCMCIA_NINJA_SCSI`, `PCMCIA_QLOGIC`, and `PCMCIA_SYM53C500`.
- **Dependencies/integration:** Enforces that these drivers are only available when both `SCSI` and `PCMCIA` are enabled, and further constrains the submenu to module builds (`&& m`).
- **Risks:** The “drivers have problems when build in, so require modules” condition is architectural policy baked into config, which matters if analyzing why these objects never appear built-in.
- **Study notes:** `PCMCIA_NINJA_SCSI` is the relevant switch for the 16-bit `nsp_cs` path; the PCI/CardBus `nsp32` driver is outside this submenu.
