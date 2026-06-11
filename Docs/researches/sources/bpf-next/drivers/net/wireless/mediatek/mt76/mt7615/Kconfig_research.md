# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/Kconfig

Source group: `group-002834-8edc24685cab`
Grouped report: `Docs/researches/groups/group-002834-8edc24685cab_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/mt7615/Kconfig`
Purpose: Kconfig surface for MT7615-family variants across PCIe, SoC WMAC, USB, and SDIO.

Important symbols/configuration:
- `MT7615_COMMON` selects shared dependencies `WANT_DEV_COREDUMP` and `MT76_CONNAC_LIB`.
- `MT7615E` is the main PCIe driver option and depends on `MAC80211` and `PCI`.
- `MT7622_WMAC` is gated behind `MT7615E`, adds SoC WMAC support, selects `REGMAP`, defaults `y`.
- `MT7663U`/`MT7663S` split USB and SDIO transports via `MT7663_USB_SDIO_COMMON`.

Dependencies:
- MAC80211 plus bus-specific subsystems (`PCI`, `USB`, `MMC`).
- Architecture gate for `MT7622_WMAC`: `ARCH_MEDIATEK || COMPILE_TEST`.

Integration role:
- Controls which objects in `Makefile` are built and which transport backends are reachable.
- Encodes family relationships: MT7615/7663 share common code but diverge by transport.

Risks:
- `MT7622_WMAC` depending on `MT7615E` means the SoC support is structurally tied to PCIe support in this tree layout.
- Feature matrix is split across several symbols; debugging missing code paths requires checking config composition.

Study notes:
- Use alongside `Makefile` to understand which source files are active for each chipset/transport.
