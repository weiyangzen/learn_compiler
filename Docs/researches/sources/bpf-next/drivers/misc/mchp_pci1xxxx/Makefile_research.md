# Research: sources/bpf-next/drivers/misc/mchp_pci1xxxx/Makefile

Source group: `group-002306-21150615134c`
Grouped report: `Docs/researches/groups/group-002306-21150615134c_research.md`

## `sources/bpf-next/drivers/misc/mchp_pci1xxxx/Makefile`
- Purpose: build recipe for the Microchip PCI1XXXX driver family.
- Important symbols/config: `obj-$(CONFIG_GP_PCI1XXXX) := mchp_pci1xxxx_gp.o mchp_pci1xxxx_gpio.o mchp_pci1xxxx_otpe2p.o`.
- Dependencies: all three objects are built together behind the same Kconfig symbol.
- Integration role: reflects the architecture split into a PCI parent plus GPIO and OTP/EEPROM auxiliary drivers.
- Risks: no per-subdriver toggles; a failure in one object breaks the whole feature set for this config.
- Study notes: the use of separate translation units matches the auxiliary-bus registration in `mchp_pci1xxxx_gp.c`.
