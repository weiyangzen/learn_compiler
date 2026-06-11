# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/Makefile

Source group: `group-002880-4694711edff0`
Grouped report: `Docs/researches/groups/group-002880-4694711edff0_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/Makefile`
- Purpose: maps Kconfig symbols to the actual `rtw88` object graph built by kbuild.
- Important composition: `rtw88_core.o` is assembled from shared logic (`main.o`, `mac80211.o`, `tx.o`, `rx.o`, `mac.o`, `phy.o`, `coex.o`, `fw.o`, `ps.o`, `sec.o`, `bf.o`, `sar.o`, `regd.o`), with `wow.o` behind `CONFIG_PM` and `led.o` behind `CONFIG_RTW88_LEDS`.
- Chip-family layering is explicit: common family libraries like `rtw88_8822b.o`, `rtw88_8723x.o`, `rtw88_88xxa.o` are separate from concrete transport/device wrappers like `rtw88_8822be.o`, `rtw88_8723du.o`, `rtw88_8812au.o`.
- Bus abstractions are also standalone modules: `rtw88_pci.o`, `rtw88_sdio.o`, `rtw88_usb.o`.
- Integration role: this is the mechanical realization of the Kconfig hierarchy. It shows which source files are shared broadly versus which are chip- or bus-specific.
- Risks: naming consistency matters because symbol/module names are tightly coupled to Kconfig. Missing an object here would produce link-time or runtime feature gaps even if Kconfig symbols exist.
- Study notes: for any feature path, identify whether it lives in core, family, device wrapper, or bus module first; that usually predicts where register programming versus transport glue resides.
