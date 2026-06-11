# Research: sources/bpf-next/drivers/phy/broadcom/Makefile

Source group: `group-002973-f2e77701081f`
Grouped report: `Docs/researches/groups/group-002973-f2e77701081f_research.md`

## `sources/bpf-next/drivers/phy/broadcom/Makefile`
- Purpose: build wiring for Broadcom PHY drivers.
- Important configuration: one-to-one object mapping for most drivers; `phy-brcm-usb-dvr.o` is a multi-object composite built from `phy-brcm-usb.o`, `phy-brcm-usb-init.o`, and `phy-brcm-usb-init-synopsys.o`.
- Integration role: clarifies which Kconfig symbols produce standalone objects versus composite modules.
- Risks: none in-file; but composite USB driver means behavior may be split across helper files not all shown here.
- Study notes: `phy-brcm-usb-init-synopsys.c` is not standalone; it plugs into the broader `phy-brcm-usb-dvr` module.
