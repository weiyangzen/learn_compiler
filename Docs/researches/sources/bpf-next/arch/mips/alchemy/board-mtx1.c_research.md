# Research: sources/bpf-next/arch/mips/alchemy/board-mtx1.c

Source group: `group-000766-8441918d3488`
Grouped report: `Docs/researches/groups/group-000766-8441918d3488_research.md`

## `sources/bpf-next/arch/mips/alchemy/board-mtx1.c`
Board support for the MTX-1 (Au1500). It sets up reboot/power-off hooks, GPIO pinmux and board LEDs, then registers software-node-described GPIO keys, watchdog, LEDs, flash, PCI host, and Ethernet overrides.

Key symbols are `mtx1_keys_init`, `mtx1_wdt_init`, `mtx1_leds_init`, `mtx1_pci_idsel`, `mtx1_irqtab`, `mtx1_pci_pd`, and `mtx1_register_devices()`. Integration role is moving older board wiring into generic platform devices and software nodes instead of board-specific drivers. Risks: platform data is heavily GPIO-number dependent, PCI slot/pin routing is encoded as a static table, and error handling logs failures but mostly continues.
