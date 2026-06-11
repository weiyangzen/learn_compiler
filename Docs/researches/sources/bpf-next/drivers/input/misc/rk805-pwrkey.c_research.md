# Research: sources/bpf-next/drivers/input/misc/rk805-pwrkey.c

Source group: `group-002024-e0afc5f2fded`
Grouped report: `Docs/researches/groups/group-002024-e0afc5f2fded_research.md`

## `sources/bpf-next/drivers/input/misc/rk805-pwrkey.c`
Rockchip RK805 power-key driver using two IRQs: falling edge for press, rising edge for release. Core flow is `rk805_pwrkey_probe()` allocating an input device, fetching both IRQs, and registering them with `devm_request_any_context_irq()`. Dependencies are basic platform IRQ and input support; there is no `regmap` or PMIC register access here. Integration is simple and wakeup-enabled via `device_init_wakeup()`, with the main study note being that correctness depends entirely on interrupt polarity provided by the parent MFD/IRQ domain.
