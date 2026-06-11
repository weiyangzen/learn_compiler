# Research: sources/bpf-next/drivers/scsi/pcmcia/nsp_debug.c

Source group: `group-003249-2d78470b38af`
Grouped report: `Docs/researches/groups/group-003249-2d78470b38af_research.md`

## `sources/bpf-next/drivers/scsi/pcmcia/nsp_debug.c`
- **Purpose:** Debug-only tracing for the 16-bit NinjaSCSI PCMCIA driver.
- **Important symbols/config:** Same opcode pretty-printers as `nsp32_debug.c`, plus `show_phase()` for the driver’s own phase enum and `show_message()` for `MsgBuffer`.
- **Dependencies/integration:** Included only under `NSP_DEBUG`; depends on `nsp_cs.h` symbols and `nsp_cs.c` state conventions.
- **Risks:** `show_phase()` calls `nsp_scsi_pointer(SCpnt)`, which is not defined in the visible subset; debug builds therefore depend on some external or missing helper. As with the PCI debug file, heavy `printk()` use can distort timing.
- **Study notes:** Best used to map the older hand-rolled phase machine rather than the hardware bus phase itself.
