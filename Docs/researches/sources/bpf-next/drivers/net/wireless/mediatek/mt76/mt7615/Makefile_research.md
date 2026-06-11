# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/Makefile

Source group: `group-002834-8edc24685cab`
Grouped report: `Docs/researches/groups/group-002834-8edc24685cab_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/Makefile`
Purpose: object composition for MT7615-family builds, separating common logic from PCIe, USB, and SDIO transport layers.

Important symbols/configuration:
- Top-level objects: `mt7615-common.o`, `mt7615e.o`, `mt7663-usb-sdio-common.o`, `mt7663u.o`, `mt7663s.o`.
- `mt7615-common-y` bundles `main.o init.o mcu.o eeprom.o mac.o debugfs.o trace.o`; `testmode.o` is conditional on `CONFIG_NL80211_TESTMODE`.
- `mt7615e-y` includes PCI/DMA/MMIO files and optionally `soc.o` when `CONFIG_MT7622_WMAC` is enabled.
- `CFLAGS_trace.o := -I$(src)` is a local include-path tweak.

Dependencies:
- Driven entirely by Kconfig symbols from `Kconfig`.

Integration role:
- Defines the compilation boundaries between shared logic and transport-specific glue.
- Shows that `dma.c` and `mac.c` are only in the PCIe/SoC path, not USB/SDIO.

Risks:
- Feature support is object-level, not just runtime-checked; missing symbol combinations can exclude expected implementations.
- Optional `soc.o` being folded into `mt7615e` reinforces the Kconfig coupling noted above.

Study notes:
- This is the quickest map of subsystem ownership: common core vs PCIe vs USB/SDIO.
- If tracing a function, verify it belongs to an object linked for the target transport.
