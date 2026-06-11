# Research: sources/bpf-next/drivers/media/common/siano/Kconfig

Source group: `group-002101-0ee8eb8c0928`
Grouped report: `Docs/researches/groups/group-002101-0ee8eb8c0928_research.md`

## `sources/bpf-next/drivers/media/common/siano/Kconfig`
- Purpose: configuration symbols for Siano mobile digital TV common code, RC support, and optional debugfs statistics dumping.
- Important symbols: `SMS_SIANO_MDTV` core tristate; `SMS_SIANO_RC` gated on `RC_CORE`; `SMS_SIANO_DEBUGFS` gated on `DEBUG_FS` and equality of USB/SDIO driver enablement.
- Dependencies: DVB core, DMA support, RC core, media common options, and transport-specific Siano drivers.
- Integration role: controls whether the common `smsmdtv`/`smsdvb` objects and optional RC/debugfs pieces are built.
- Risks: `SMS_SIANO_DEBUGFS` has a stricter dependency (`SMS_USB_DRV = SMS_SDIO_DRV`) than the others; RC support is a bool, not tristate, so it is compiled into the common module when enabled.
- Study notes: build graph matters because the Makefile conditionally appends objects based on these symbols.
