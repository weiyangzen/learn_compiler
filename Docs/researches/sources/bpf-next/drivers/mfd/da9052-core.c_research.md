# Research: sources/bpf-next/drivers/mfd/da9052-core.c

Source group: `group-002289-b70520f02cff`
Grouped report: `Docs/researches/groups/group-002289-b70520f02cff_research.md`

## `sources/bpf-next/drivers/mfd/da9052-core.c`
- Purpose: DA9052/DA9053 PMIC MFD core; defines regmap access policy, exported ADC helpers, fault-log handling, and child-device registration.
- Important symbols/config: `da9052_regmap_config` uses 8-bit reg/value widths with `REGCACHE_MAPLE`; `da9052_reg_readable/writeable/volatile()` hardcode the register ABI; `da9052_subdev_info` and optional `da9052_tsi_subdev_info` describe spawned functions.
- Dependencies/integration: relies on `da9052_reg_read/write()`, `da9052_irq_init/exit()`, platform data init hook, and property `dlg,tsi-as-adc`; `da9052_adc_manual_read()` waits on `done`, which is completed by the ADC IRQ path in `da9052-irq.c`.
- Risks: the temperature lookup table contains a conspicuous outlier `570366`, which looks typo-prone; `da9052_adc_read_temp()` treats `tbat <= 0` as failure, so raw zero cannot map through the table; register allowlists are large and manual, so drift vs silicon docs is easy.
- Study notes: init flow is `clear_fault_log -> pdata init -> irq init -> mfd_add_devices -> optional TSI child`; manual ADC builds a 10-bit result from `ADC_RES_H/L`.
