# Research: sources/bpf-next/drivers/base/isa.c

Source group: `group-001054-89e09c621558`
Grouped report: `Docs/researches/groups/group-001054-89e09c621558_research.md`

## `sources/bpf-next/drivers/base/isa.c`
- Purpose: generic ISA bus support and helper registration for `struct isa_driver`.
- Important symbols: `isa_register_driver()`, `isa_unregister_driver()`, `isa_bus_type`, private `struct isa_dev`, and the singleton parent device `isa_bus`.
- Matching model: each created ISA child device stores the target `isa_driver` in `platform_data`; `isa_bus_match()` checks identity first, then optional driver `match()` callback by numeric slot/id.
- Dependencies: generic bus/device APIs, DMA mask setup (`24-bit`), and ISA-specific driver callbacks (`probe/remove/shutdown/suspend/resume`).
- Integration role: wraps older ISA-style multi-instance driver registration in normal driver-core objects so each logical ISA function becomes a device.
- Risks / study notes: `platform_data` is cleared on failed match callback, preventing repeated futile matches; registration creates `ndev` separate child devices and tears all of them down on the first failure.
