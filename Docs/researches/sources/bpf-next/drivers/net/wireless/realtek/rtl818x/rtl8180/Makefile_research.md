# Research: sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8180/Makefile

Source group: `group-002853-4be353ae93d4`
Grouped report: `Docs/researches/groups/group-002853-4be353ae93d4_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtl818x/rtl8180/Makefile`
- Purpose: object composition for the PCI `rtl818x_pci` module.
- Important symbols/config: `rtl818x_pci-objs := dev.o rtl8225.o sa2400.o max2820.o grf5101.o rtl8225se.o`, `obj-$(CONFIG_RTL8180) += rtl818x_pci.o`, and `ccflags-y += -I $(src)/..`.
- Dependencies/integration: shows RF backend modules are linked into one driver and that headers are shared one directory up.
- Risks/study notes: RF selection is runtime, not build-time, because multiple backends are always linked.
