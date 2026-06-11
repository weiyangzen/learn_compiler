# Research: sources/bpf-next/drivers/misc/bh1770glc.c

Source group: `group-002301-290d990e8ff3`
Grouped report: `Docs/researches/groups/group-002301-290d990e8ff3_research.md`

## `sources/bpf-next/drivers/misc/bh1770glc.c`
- Purpose: I2C driver for BH1770GLC / SFH7770 ambient-light and proximity sensors, exposing sysfs controls/results and managing power, IRQs, calibration, thresholds, and persistence filtering.
- Key symbols: `struct bh1770_chip` holds runtime state; `bh1770_detect()` distinguishes ROHM vs OSRAM variants and sets correction coefficients; `bh1770_chip_on/off()`, `bh1770_lux_*`, and `bh1770_prox_*` implement measurement/control; `bh1770_irq()` handles threaded interrupt flow and reschedules delayed proximity fallback work.
- Dependencies/integration: uses I2C SMBus ops, runtime PM, regulator bulk APIs, platform data (`bh1770_platform_data`), sysfs attributes, and waitqueues for first-lux-result synchronization.
- Risks: sysfs is the main userspace ABI here, and many setters assume chip mutex plus runtime-PM state are coherent. Several helper return values are ignored in internal flows. Proximity logic intentionally fakes “no proximity” via delayed work because hardware lacks a matching interrupt, so behavior depends on timing.
- Study notes: the important model is “raw hardware value -> adjusted/calibrated logical value”; thresholds written to hardware are reverse-transformed. Power-on starts ALS unconditionally because proximity logic depends on ambient-light context.
