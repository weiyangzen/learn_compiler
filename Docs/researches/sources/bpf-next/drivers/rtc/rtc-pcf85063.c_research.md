# Research: sources/bpf-next/drivers/rtc/rtc-pcf85063.c

Source group: `group-003147-7365bf9c4ab5`
Grouped report: `Docs/researches/groups/group-003147-7365bf9c4ab5_research.md`

## `sources/bpf-next/drivers/rtc/rtc-pcf85063.c`
- Purpose: RTC driver family for `PCF85063*` and Micro Crystal `RV8263/RV8063`, with time/alarm, drift offset calibration, 1-byte battery-backed RAM, optional IRQ wake, and optional clock-output registration.
- Important symbols/config: `struct pcf85063_config` carries `regmap` layout plus `has_alarms`/`force_cap_7000`; the per-variant `config_*` objects select register span and capabilities; `pcf85063_rtc_ops` exposes time, alarm, offset, and `RTC_VL_READ`.
- Dependencies: `regmap`, RTC core, common clock framework, NVMEM, I2C/SPI, OF properties like `quartz-load-femtofarads` and `clock-output-names`.
- Integration role: `pcf85063_probe()` is the shared core; bus-specific probes only build the right regmap and config. Alarm IRQs are optional and enable wake IRQ handling. `devm_rtc_nvmem_register()` exposes the single RAM byte.
- Risks: software reset on oscillator-stop is automatic for the `PCF85063A` path, which is good for recovery but hides power-loss history once rewritten. Clock-output handling reads/writes `CTRL2`, so consumers of alarm bits and clkout bits share one control register.
- Study notes: offset calibration is implemented with two step sizes (`4340` and `4069`) and chooses the lower-error encoding. `rv8063` differs mainly by SPI flag masks and forced 7000 fF load.
