# Research: sources/bpf-next/drivers/ata/ahci.h

Source group: `group-001041-39a5d0f31bf5`
Grouped report: `Docs/researches/groups/group-001041-39a5d0f31bf5_research.md`

## `sources/bpf-next/drivers/ata/ahci.h`
- Purpose: shared AHCI register definitions, bitfields, DMA layout constants, private data structures, inline helpers, and exported libahci function declarations used by both PCI and platform drivers.
- Important symbols/config: register offsets like `HOST_*`, `PORT_*`, DMA sizing constants such as `AHCI_MAX_CMDS`, `AHCI_CMD_TBL_SZ`, and quirk flags `AHCI_HFLAG_*`. `struct ahci_host_priv` is the key cross-driver state object; `struct ahci_port_priv` stores per-port DMA/FIS/FBS/LED state.
- Dependencies/integration: includes PCI, clock, PHY, regulator, and libata headers because platform drivers populate optional resources directly into `ahci_host_priv`. `AHCI_SHT()` standardizes SCSI host templates across drivers.
- Risks/quirks: structure fields like `start_engine`, `stop_engine`, `irq_handler`, `phys[]`, and port masks are mutation points used by many glue drivers; changes ripple widely. `mask_port_map` semantics are subtle: zero means “all available,” not “no ports.”
- Study notes: this header defines the contract between generic AHCI code and all glue drivers. Understanding `ahci_host_priv` plus `AHCI_HFLAG_*` is prerequisite for reading the rest of the directory.
