# Research: sources/bpf-next/drivers/media/rc/gpio-ir-tx.c

Source group: `group-002229-86663a9ba239`
Grouped report: `Docs/researches/groups/group-002229-86663a9ba239_research.md`

## `sources/bpf-next/drivers/media/rc/gpio-ir-tx.c`
- Purpose: generic GPIO bit-banging IR transmitter.
- Important symbols: `struct gpio_ir`, `gpio_ir_tx_modulated/unmodulated`, carrier/duty-cycle setters, and `tx_ir` callback.
- Dependencies: GPIO descriptors, rc-core raw TX APIs, high-resolution time helpers (`ktime`, `ndelay`, `udelay`, `mdelay`), OF match `"gpio-ir-tx"`.
- Integration role: provides a simple software transmitter backend for rc-core on any platform with a controllable GPIO.
- Risks: IRQs are disabled for the whole transmit operation; timing accuracy depends on CPU availability and busy-wait loops; PREEMPT_RT is excluded at Kconfig level for the paired driver.
- Study notes: carrier modulation is synthesized in software from `carrier` and `duty_cycle`; default is 38 kHz at 50%.
