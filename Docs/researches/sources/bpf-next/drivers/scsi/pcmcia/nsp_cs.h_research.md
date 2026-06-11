# Research: sources/bpf-next/drivers/scsi/pcmcia/nsp_cs.h

Source group: `group-003249-2d78470b38af`
Grouped report: `Docs/researches/groups/group-003249-2d78470b38af_research.md`

## `sources/bpf-next/drivers/scsi/pcmcia/nsp_cs.h`
- **Purpose:** Header for the 16-bit PCMCIA NinjaSCSI driver: register map, phase encodings, per-command/per-host state, and prototypes.
- **Important symbols/config:** Register/bit definitions like `IRQSTATUS_*`, `SCSIBUSCTRL`, `TRANSFERMODE`, phase macros `BUSPHASE_*`, state enums `enum _scsi_phase`, `enum _burst_mode`, and runtime structs `sync_data`, `nsp_hw_data`, `scsi_info_t`.
- **Dependencies/integration:** Shared by `nsp_cs.c`, `nsp_io.h`, `nsp_message.c`, and `nsp_debug.c`. The structure layout determines what `scsi_cmd_priv()` and `host->hostdata` contain at runtime.
- **Risks:** The design assumes legacy `struct scsi_pointer` use and direct scatterlist virtual access. `MmioAddress` is stored as `unsigned long`, not `void __iomem *`, matching the older style in `nsp_io.h`.
- **Study notes:** Keep this open while reading `nspintr()`: phase transitions and FIFO mode bits are much easier to decode from the macros here.
