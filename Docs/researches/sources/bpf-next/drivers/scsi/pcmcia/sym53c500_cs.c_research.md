# Research: sources/bpf-next/drivers/scsi/pcmcia/sym53c500_cs.c

Source group: `group-003249-2d78470b38af`
Grouped report: `Docs/researches/groups/group-003249-2d78470b38af_research.md`

## `sources/bpf-next/drivers/scsi/pcmcia/sym53c500_cs.c`
- **Purpose:** Standalone PCMCIA SCSI driver for newer Bus Toaster-style cards using the Symbios 53c500 controller.
- **Important symbols/config:** Tunables `SYM53C500_DEBUG`, `VERBOSE_SYM53C500_DEBUG`, `USE_FAST_PIO`; per-host state `struct sym53c500_data`; interrupt handler `SYM53C500_intr`; PIO engines `SYM53C500_pio_read/write`; sysfs attribute `fast_pio`; host template `sym53c500_driver_template`.
- **Dependencies/integration:** Uses PCMCIA socket services and the SCSI midlayer directly, without a separate shared core. Scatter/gather data movement is done via `sg_virt()` and PIO.
- **Risks:** Single-command model via `current_SC` means no parallel command handling. Manual `release_region()` calls appear even though the visible config path does not explicitly `request_region()`, so resource ownership is potentially mismatched. Message handling is simple and rejects some target messages with ATN rather than richer recovery.
- **Study notes:** This driver is useful as a compact example of a phase-driven SCSI PIO state machine, and the `fast_pio` sysfs knob is the main visible runtime tuning hook.
