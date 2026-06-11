# Research: sources/bpf-next/drivers/mfd/menelaus.c

Source group: `group-002292-d906b1130339`
Grouped report: `Docs/researches/groups/group-002292-d906b1130339_research.md`

## `sources/bpf-next/drivers/mfd/menelaus.c`
- Large legacy Menelaus PMIC core: implements raw register IO, software IRQ masking/acking with deferred work, MMC slot/power helpers, voltage programming helpers (`menelaus_set_vmem/vio/vmmc/vaux/vdcdc/vcore_hw`), optional RTC support, and a singleton device model via `the_menelaus`.
- Integration role is both MFD-like service provider and exported board helper library; many functions are `EXPORT_SYMBOL()` APIs used directly by other board code. Risks/study notes: the singleton global makes multi-instance support impossible, interrupt handling is serialized through a workqueue because I2C cannot be used in hardirq context, and several global hooks (`pm_power_off`, RTC callbacks, MMC callbacks) reflect old kernel integration styles.
