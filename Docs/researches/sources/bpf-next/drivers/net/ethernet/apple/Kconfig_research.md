# Research: sources/bpf-next/drivers/net/ethernet/apple/Kconfig

Source group: `group-002390-68be64a26b81`
Grouped report: `Docs/researches/groups/group-002390-68be64a26b81_research.md`

## `sources/bpf-next/drivers/net/ethernet/apple/Kconfig`
- Purpose: vendor menu and driver options for legacy Apple Ethernet devices.
- Important symbols/config: `NET_VENDOR_APPLE` gate plus three drivers: `MACE`, `BMAC`, and `MACMACE`; `MACE_AAUI_PORT` adds a default-port policy knob.
- Dependencies/integration: purely Kconfig; depends on old PowerPC/Mac architectures and selects `CRC32` for the affected drivers.
- Risks/study notes: this is legacy-platform configuration only; no direct overlap with the APM/X-Gene code besides sharing the Ethernet driver tree.
