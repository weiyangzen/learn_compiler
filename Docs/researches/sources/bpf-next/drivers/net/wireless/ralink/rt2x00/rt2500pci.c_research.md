# Research: sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2500pci.c

Source group: `group-002849-825c475b14aa`
Grouped report: `Docs/researches/groups/group-002849-825c475b14aa_research.md`

## `sources/bpf-next/drivers/net/wireless/ralink/rt2x00/rt2500pci.c`
- Purpose: PCI/PCMCIA driver implementation for RT2560-family hardware, following the same rt2x00 backend pattern as RT2400 but with a richer RF set and descriptor/register model.
- Important symbols: BBP/RF/EEPROM helpers, per-feature config routines, ring/register init, IRQ/tasklets, EEPROM fallback/defaulting logic, multiple RF channel tables (`RF2522/2523/2524/2525/2525E/5222`), and `rt2500pci_ops`.
- Dependencies: rt2x00 core/MMIO/PCI, mac80211, EEPROM 93cx6, and `rt2500pci.h` register definitions referenced throughout.
- Integration role: chip-specific implementation selected by PCI ID `0x1814:0x0201`, exposing standard rt2x00/mac80211 hooks.
- Risks: same low-level fragility as RT2400, plus more RF variants and more EEPROM-derived behavior. `validate_eeprom()` silently synthesizes defaults when fields are `0xffff`, which improves survivability but can mask bad EEPROM contents. Probe sets `rssi_offset` from EEPROM and then later unconditionally to `DEFAULT_RSSI_OFFSET`, which is worth double-checking in full context because it appears to overwrite calibration-derived data.
- Study notes: compare against `rt2400pci.c` to separate framework boilerplate from RT2500-specific behavior. The RF table selection path in `rt2500pci_probe_hw_mode()` is a key hardware-capability branch.
