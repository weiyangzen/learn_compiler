# Research: sources/bpf-next/drivers/scsi/pcmcia/qlogic_stub.c

Source group: `group-003249-2d78470b38af`
Grouped report: `Docs/researches/groups/group-003249-2d78470b38af_research.md`

## `sources/bpf-next/drivers/scsi/pcmcia/qlogic_stub.c`
- **Purpose:** PCMCIA front-end for QLogic FAS408-based cards.
- **Important symbols/config:** `INT_TYPE` is fixed to `0` for PCMCIA signaling, host template `qlogicfas_driver_template`, wrapper functions `qlogic_detect`, `qlogic_probe/config/release/resume`, and device table `qlogic_ids`.
- **Dependencies/integration:** Reuses generic logic from `../qlogicfas408.h` and the SCSI midlayer; PCMCIA code just provisions resources, applies a few vendor-specific register pokes, and requests IRQs.
- **Risks:** `info->manf_id` is used in `qlogic_config()` and `qlogic_resume()` but is never assigned in visible code, so the manufacturer-specific quirk path appears dead or uninitialized. Resource and IRQ cleanup assume `info->host` is valid after probe success.
- **Study notes:** Another bus-glue file; the key local behavior is the vendor quirk and alternate base-offset handling for 32-byte I/O windows.
