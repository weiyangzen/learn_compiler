# Research: sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-offsets.h

Source group: `group-002175-9199877a5cba`
Grouped report: `Docs/researches/groups/group-002175-9199877a5cba_research.md`

## `sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-offsets.h`
- Purpose: computes the external SDRAM memory map shared by display, OSD, motion, audio, capture, reference, MPEG, and JPEG engines.
- Important symbols/config:
  - `SOLO_*_EXT_ADDR` / `SOLO_*_EXT_SIZE` macros build a packed layout from `solo_dev->{type,sdram_size,nr_chans}`.
  - `SOLO_CAP_PAGE_SIZE` and `SOLO_CAP_EXT_SIZE()` size capture buffers conservatively.
  - `SOLO_MP4E_EXT_SIZE()` and `SOLO_JPEG_EXT_SIZE()` use `clamp()` to partition remaining SDRAM between MPEG and JPEG while preserving a minimum JPEG reservation.
- Dependencies/integration:
  - This header underpins DMA addresses used in audio, display capture, motion, and encoder code.
  - `solo_p2m_init()` validates `SOLO_SDRAM_END(solo_dev) <= sdram_size`.
- Risks:
  - Arithmetic is all macro-based and tightly coupled to device fields; misuse can produce invalid regions with no type checking.
  - `__SOLO_JPEG_MIN_SIZE(__solo)` is defined twice identically.
- Study notes:
  - The layout is dynamic, not fixed: 6010 vs 6110, channel count, and detected SDRAM size all affect addresses.
