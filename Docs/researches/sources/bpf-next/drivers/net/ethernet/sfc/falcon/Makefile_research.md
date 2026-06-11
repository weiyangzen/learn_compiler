# Research: sources/bpf-next/drivers/net/ethernet/sfc/falcon/Makefile

Source group: `group-002638-db78b025c8aa`
Grouped report: `Docs/researches/groups/group-002638-db78b025c8aa_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/falcon/Makefile`
Purpose: build recipe for the Falcon driver objects.

Important symbols/configuration:
- `sfc-falcon-y`: core object list, including datapath (`tx.o`, `rx.o`), device logic (`efx.o`, `nic.o`, `farch.o`, `falcon.o`), ethtool/selftest, PHY drivers, board support.
- `sfc-falcon-$(CONFIG_SFC_FALCON_MTD) += mtd.o`: conditional inclusion of flash/EEPROM support.
- `obj-$(CONFIG_SFC_FALCON) += sfc-falcon.o`: emits the aggregate module/object when enabled.

Dependencies:
- Tied directly to `CONFIG_SFC_FALCON` and `CONFIG_SFC_FALCON_MTD`.
- Object composition reveals subsystem boundaries within the Falcon implementation.

Integration role:
- Defines the translation unit composition of the `sfc-falcon` module.
- Shows that Falcon ethtool support is not shared with `ethtool_common.c`; it uses its own `falcon/ethtool.c`.

Risks:
- Build ordering is mostly conventional; the main maintenance risk is stale object lists when new Falcon-specific sources are added.

Study notes:
- This file is a quick index for the Falcon codebase: it tells you which `.c` files matter for probe, datapath, PHY, selftest, and tooling.
