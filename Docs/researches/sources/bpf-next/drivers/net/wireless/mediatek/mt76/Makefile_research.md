# Research: sources/bpf-next/drivers/net/wireless/mediatek/mt76/Makefile

Source group: `group-002832-798216692101`
Grouped report: `Docs/researches/groups/group-002832-798216692101_research.md`

## `sources/bpf-next/drivers/net/wireless/mediatek/mt76/Makefile`
- Purpose: object composition for the shared `mt76` core and its transport/library variants.
- Important symbols/config: `mt76-y` core object list (`mmio.o`, `dma.o`, `mac80211.o`, `scan.o`, `channel.o`, etc.), transport libs (`mt76-usb`, `mt76-sdio`), reusable libs (`mt76x02-lib`, `mt76-connac-lib`, `mt792x-lib`), local trace include flags, and subdirectory object inclusion for chipset families.
- Dependencies/integration/risk/study: this is the build map that reveals subsystem boundaries: core queue/mac80211 code, transport shims, family libraries, then per-chip implementations. Risk is mostly build-graph related; the special `CFLAGS_*trace.o := -I$(src)` lines matter because trace sources depend on local generated headers/include paths.
