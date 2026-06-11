# Research: sources/bpf-next/drivers/iio/light/lm3533-als.c

Source group: `group-001954-3bc9926eb684`
Grouped report: `Docs/researches/groups/group-001954-3bc9926eb684_research.md`

## `sources/bpf-next/drivers/iio/light/lm3533-als.c`
- Purpose: platform/MFD child driver for the LM3533 ambient-light block, exposing ADC readings, zone-based output-current tables, and threshold/hysteresis event controls.
- Important symbols/config: `lm3533_als_get_zone()` uses cached `atomic_t zone` when interrupts are enabled; `lm3533_als_get_target_reg()` and `lm3533_als_get_threshold_reg()` compute the device’s mapper/threshold register layout; many custom sysfs attributes are synthesized through `struct lm3533_als_attribute`.
- Dependencies/integration: depends on parent MFD helpers from `<linux/mfd/lm3533.h>` (`lm3533_read/write/update`), requires platform data (`struct lm3533_als_platform_data`), optionally installs a threaded IRQ, and registers an IIO direct-mode device with attribute groups.
- Risks/study notes: threshold writes are serialized with `thresh_mutex` and explicitly reject “negative hysteresis”; interrupt-enabled zone reads rely on cached state rather than rereading hardware; integration is tightly coupled to parent platform data and MFD plumbing, so this file is not standalone.
