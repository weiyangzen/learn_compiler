# Research: sources/bpf-next/drivers/rtc/rtc-pcf85363.c

Source group: `group-003147-7365bf9c4ab5`
Grouped report: `Docs/researches/groups/group-003147-7365bf9c4ab5_research.md`

## `sources/bpf-next/drivers/rtc/rtc-pcf85363.c`
- Purpose: I2C RTC driver for `PCF85263` and `PCF85363`, with time/alarm support, optional IRQ wake, load-capacitance tuning, and variant-dependent NVRAM exposure.
- Important symbols/config: `struct pcf85x63_config` selects regmap span plus `num_nvram`; `pcf_85263_config` exposes 1-byte `CTRL_RAMBYTE`, while `pcf_85363_config` exposes a 64-byte RAM window at `CTRL_RAM`; `rtc_ops` implements alarm support.
- Dependencies: `regmap`, RTC, NVMEM, OF match data, I2C.
- Integration role: `pcf85363_probe()` chooses config from OF data, sets quartz load, configures `INTA` pin for wake/alarm use, registers up to two NVMEM devices, and exposes alarm only when IRQ or wakeup-source is present.
- Risks: `nvmem_cfg[]` is a static mutable array whose `.priv` field is rewritten per probe, which is fragile if multiple devices probe concurrently or lifetime assumptions change. Alarm enable uses only `INTA_EN`/`FLAGS_A1F`; second alarm block is defined in registers but not surfaced.
- Study notes: the `set_time()` sequence uses `CTRL_STOP_EN` plus `RESET_CPR` before rewriting the calendar registers. This file is a good example of one driver handling two closely related RTCs by swapping NVRAM backends and register ranges.
