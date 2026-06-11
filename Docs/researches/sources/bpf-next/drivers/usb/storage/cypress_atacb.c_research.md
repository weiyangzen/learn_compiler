# Research: sources/bpf-next/drivers/usb/storage/cypress_atacb.c

Source group: `group-003458-1917c346f7ea`
Grouped report: `Docs/researches/groups/group-003458-1917c346f7ea_research.md`

## `sources/bpf-next/drivers/usb/storage/cypress_atacb.c`
- Purpose: extends transparent SCSI transport with ATA PASS-THROUGH emulation over Cypress ATACB vendor commands on supported USB/ATA bridges.
- Important symbols: `cypress_atacb_passthrough()` intercepts `ATA_12` and `ATA_16`, rewrites them into a vendor-specific 16-byte command (`0x24/0x24` header), and optionally synthesizes ATA Return Descriptor sense data when `CK_COND` is requested.
- Integration role: `cypress_probe()` selects either ATACB-enhanced or plain transparent SCSI mode depending on descriptor string-index heuristics that identify older CY7C68300 A-revision hardware.
- Dependencies: usb-storage transparent protocol helper, SCSI error helpers, ATA constants from `linux/ata.h`, and unusual-device tables from `unusual_cypress.h`.
- Risks: only limited ATA protocols are accepted (`no data`, `PIO in`, `PIO out`); LBA48 is rejected despite ATA_16 support if upper bytes are nonzero; command rewriting mutates `srb->cmnd` in place and must carefully restore it on every path.
- Study notes: the sense-building path reads ATA taskfile registers by issuing a second vendor command and repackaging the result into descriptor-format sense.
