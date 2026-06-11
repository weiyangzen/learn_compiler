# Research: sources/bpf-next/include/linux/lis3lv02d.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/lis3lv02d.h`
- Purpose: platform-data contract for LIS3/LIS302DL-family accelerometer drivers. It encodes board-specific click, wakeup/free-fall, interrupt, filter, axis remap, self-test, and resource-hook settings.
- Important symbols: `struct lis3lv02d_platform_data`; click flags (`LIS3_CLICK_*`); IRQ routing/polarity bits (`LIS3_IRQ*`, `LIS3_IRQ_OPEN_DRAIN`, `LIS3_IRQ_ACTIVE_LOW`); wakeup axis flags; hipass filter bits; axis remap constants including inverted axes; `LIS3_USE_BLOCK_READ`.
- Dependencies/integration: uses kernel fixed-width types (`s8/s16/u16`); consumed by sensor driver probe/init code and optional board callbacks `setup_resources()` / `release_resources()`.
- Risks/study notes: many fields are chip-variant-specific and silently ignored for unsupported parts; axis remap uses signed sentinel values, so callers must validate orientation tables carefully; `default_rate == 0` is a semantic value, not “unset”.
