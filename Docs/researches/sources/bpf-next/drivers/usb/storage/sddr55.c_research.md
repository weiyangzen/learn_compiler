# Research: sources/bpf-next/drivers/usb/storage/sddr55.c

Source group: `group-003459-c3cc4b82e2c0`
Grouped report: `Docs/researches/groups/group-003459-c3cc4b82e2c0_research.md`

## `sources/bpf-next/drivers/usb/storage/sddr55.c`
- Purpose: SmartMedia driver for SanDisk SDDR-55, with its own bulk-only vendor command set, media map parsing, and block remap handling for writes.
- Important symbols/config: `sddr55_card_info` tracks geometry, read-only/fatal state, per-device sense buffer, last access time, and LBA↔PBA maps; `sddr55_status()`, `sddr55_get_capacity()`, and `sddr55_read_map()` derive current card state; `sddr55_read_data()` / `sddr55_write_data()` operate through bounce buffers one logical block at a time.
- Dependencies/integration: `sddr55_transport()` synthesizes `INQUIRY`, `MODE_SENSE_10`, `REQUEST_SENSE`, and handles `READ/WRITE_10` using map lookups; probe installs this as a fully custom transport with a no-op reset callback.
- Risks/study notes: mapping logic enforces a 250/256 logical-to-physical usage pattern and can force the card read-only on inconsistencies; `sddr55_reset()` does nothing, so recovery is limited; status polling and sense-setting are simple and device-specific rather than standards-rich.
