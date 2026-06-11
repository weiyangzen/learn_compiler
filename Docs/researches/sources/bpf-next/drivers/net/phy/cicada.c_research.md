# Research: sources/bpf-next/drivers/net/phy/cicada.c

Source group: `group-002693-9b00589ca3b9`
Grouped report: `Docs/researches/groups/group-002693-9b00589ca3b9_research.md`

## `sources/bpf-next/drivers/net/phy/cicada.c`
- Purpose: basic driver for Cicada/Vitesse CIS8201/CIS8204 gigabit PHYs with init and interrupt support.
- Important symbols/config: `cis820x_config_init()` writes default values to auxiliary and extended control registers; `cis820x_config_intr()` toggles the interrupt mask register; `cis820x_handle_interrupt()` checks the status register and triggers phylib state handling.
- Dependencies: plain phylib register reads/writes, no vendor helper library.
- Integration role: registers two driver entries differentiated by PHY ID/mask, both sharing the same simple logic.
- Risks: almost no PHY-specific read-status or AN customization, so behavior is mostly delegated to generic phylib. The module description has a typo (“Cicadia”), but that is cosmetic.
- Study notes: very old-style driver with many legacy includes; most of them are unused in the visible code and reflect historical kernel patterns rather than current functional dependencies.
