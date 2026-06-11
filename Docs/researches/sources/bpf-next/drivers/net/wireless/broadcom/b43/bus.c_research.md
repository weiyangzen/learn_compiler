# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43/bus.c

Source group: `group-002772-170b190d76ca`
Grouped report: `Docs/researches/groups/group-002772-170b190d76ca_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43/bus.c`
- **Purpose:** Bus abstraction layer implementing `b43_bus_dev` operations for BCMA and SSB.
- **Important symbols/config:** `b43_bus_dev_bcma_init()` and `b43_bus_dev_ssb_init()` populate function pointers for power, enable/disable, register reads/writes, block transfers, and metadata extraction; `b43_bus_get_wldev()` / `b43_bus_set_wldev()` bridge driver-private storage.
- **Integration role:** Hides BCMA vs SSB differences from the rest of `b43`; higher layers use the function pointers exposed in `bus.h` and wrapped again by inlines in `b43.h`.
- **Dependencies:** BCMA/SSB APIs, plus an optional BCM47XX BCMA flush-write quirk for BCM4716.
- **Risks:** BCMA power-management hooks are stubbed to `0` with commented-out calls, so bus powerdown/powerup behavior is intentionally incomplete here; bus metadata correctness is critical because later subsystems inspect board/chip/core/SPROM fields.
- **Study notes:** Good file for understanding what the driver assumes every bus backend must provide.
