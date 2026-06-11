# Research: sources/bpf-next/include/linux/mfd/wm8350/comparator.h

Source group: `group-003782-607965c07fc6`
Grouped report: `Docs/researches/groups/group-003782-607965c07fc6_research.md`

## `sources/bpf-next/include/linux/mfd/wm8350/comparator.h`
- Purpose: AUXADC/comparator register map and public readback API for the WM8350.
- Important symbols: ADC control/readback registers, generic comparator control/threshold registers, IRQ IDs for data-ready and comparator events, channel IDs (`WM8350_AUXADC_*`), and `wm8350_read_auxadc()`.
- Important configuration: ADC conversion behavior is controlled through polling, calibration, wait, and mask mode fields; readback words include scale/reference flags plus 12-bit data; comparator registers choose source, polarity (`*_GT`), and threshold.
- Dependencies/integration: forward-declares `struct wm8350`; likely used by hwmon, charger/power logic, and any subsystem needing voltages or temperature from the PMIC’s ADC.
- Risks: conversion units differ by source, and only one coefficient constant (`WM8350_AUX_COEFF`) is exposed for USB/LINE/BATT scaling; callers must not assume all channels share the same physical conversion.
- Study notes: the API suggests synchronous read access layered over core/IRQ machinery in `wm8350/core.h`; comparator functionality is split from general GPIO/IRQ handling even though events feed the shared interrupt controller.
