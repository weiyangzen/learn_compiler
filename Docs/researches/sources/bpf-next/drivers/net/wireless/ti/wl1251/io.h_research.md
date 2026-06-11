# Research: sources/bpf-next/drivers/net/wireless/ti/wl1251/io.h

Source group: `group-002914-e5ef7440be21`
Grouped report: `Docs/researches/groups/group-002914-e5ef7440be21_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/io.h`
- Purpose: exposes low-level 32-bit and ELP register access helpers plus partition/memory IO APIs.
- Important symbols/config: `HW_ACCESS_*` constants describe the host-visible partition registers and max ranges; inline `wl1251_read32()` / `wl1251_write32()` perform endian conversion through the transport; `wl1251_read_elp()` / `wl1251_write_elp()` use bus-specific fast paths if available.
- Dependencies/integration: depends on `wl1251.h`; used by boot, power-save, RX/TX, EEPROM, and register access code.
- Risks/study notes: `wl->buffer_32` is reused scratch storage inside `struct wl1251`, so callers rely on the driver’s external serialization rather than per-access isolation.
