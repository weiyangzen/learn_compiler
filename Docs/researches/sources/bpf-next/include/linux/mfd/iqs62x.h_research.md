# Research: sources/bpf-next/include/linux/mfd/iqs62x.h

Source group: `group-003775-13f360cf1a6a`
Grouped report: `Docs/researches/groups/group-003775-13f360cf1a6a_research.md`

## `sources/bpf-next/include/linux/mfd/iqs62x.h`
Purpose: shared product/firmware/event model for Azoteq IQS62x multi-function sensors. Important symbols: product and hardware IDs, variant-specific flag register addresses, event-mask constants, key/event counts, enums for UI selection, event register categories, and individual event flags, plus `struct iqs62x_event_data`, `iqs62x_event_desc`, `iqs62x_dev_desc`, and `iqs62x_core`. Dependencies/integration: child devices are described as MFD cells inside `iqs62x_dev_desc`; the core tracks a regmap, notifier chain, firmware block list, ATI/firmware completions, and cached event bitmap. Risks/study notes: device behavior is highly table-driven through `iqs62x_dev_desc`, so correctness depends on matching product IDs with the right descriptor tables not visible here. Event handling spans both per-register decode tables and a global cached bitmap.
