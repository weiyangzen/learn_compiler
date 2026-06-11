# Research: sources/bpf-next/drivers/hwmon/via686a.c

Source group: `group-001898-816045b4bf7e`
Grouped report: `Docs/researches/groups/group-001898-816045b4bf7e_research.md`

## `sources/bpf-next/drivers/hwmon/via686a.c`
- Purpose: legacy hwmon driver for the VIA VT82C686A/B southbridge’s embedded LM78-like monitor, reached indirectly through PCI setup plus ISA I/O.
- Important symbols: `struct via686a_data` caches voltages, temps, fans, fan divisors, and alarm bits; conversion helpers are substantial, especially the temperature LUT/interpolation path (`temp_lut[]`, `via_lut[]`, `TEMP_FROM_REG10()`).
- Configuration/integration: PCI probe can optionally force/enable the sensor base address with `force_addr`, then registers a platform driver/device pair on the ISA window; the PCI probe intentionally returns `-ENODEV` afterward so other PCI drivers can still bind the southbridge.
- Sysfs surface: entirely manual, exposing voltage inputs with min/max, three temperatures with limits/hysteresis, two fans with divisors, aggregate/per-channel alarms, and `name`.
- Risks/study notes: only one device is supported (`pdev` and `s_bridge` are global singletons); the mixed PCI/platform pattern and “return failure on successful probe” behavior are intentional but non-obvious and easy to misread during code study.
