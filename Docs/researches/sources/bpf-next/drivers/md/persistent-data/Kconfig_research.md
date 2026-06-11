# Research: sources/bpf-next/drivers/md/persistent-data/Kconfig

Source group: `group-002094-56294a2dd057`
Grouped report: `Docs/researches/groups/group-002094-56294a2dd057_research.md`

## `sources/bpf-next/drivers/md/persistent-data/Kconfig`
- Purpose: build switch for the device-mapper persistent metadata library.
- Important symbols/configuration: `CONFIG_DM_PERSISTENT_DATA` is `tristate`, depends on `BLK_DEV_DM`, and selects `CRC32` plus `DM_BUFIO`.
- Dependencies: ties the library to device-mapper and bufio-backed metadata IO; checksum support is mandatory.
- Integration role: enables the reusable metadata primitives used by DM targets such as thin provisioning.
- Risks: no extra feature toggles here; all behavior differences are compiled into the library code rather than exposed as Kconfig options.
- Study notes: `DM_BUFIO` and CRC selection explain why block management code is built around bufio clients and validator checksums.
