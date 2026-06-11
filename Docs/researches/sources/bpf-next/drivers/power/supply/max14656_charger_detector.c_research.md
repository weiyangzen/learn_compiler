# Research: sources/bpf-next/drivers/power/supply/max14656_charger_detector.c

Source group: `group-003106-ff43d4f3235e`
Grouped report: `Docs/researches/groups/group-003106-ff43d4f3235e_research.md`

## `sources/bpf-next/drivers/power/supply/max14656_charger_detector.c`
- Purpose: USB charger-detector driver for MAX14656/AL32, translating hardware charger classification into a `power_supply` type plus online state.
- Important symbols/config: `max14656_hw_init()` validates the vendor/revision, enables ADC + interrupting low-power mode, and unmasks charger-type interrupts; `max14656_irq_worker()` block-reads device/interrupt/status registers, updates `psy_desc.type`, and flips `online`.
- Dependencies/integration: SMBus byte/block access, an IRQ line, delayed work for debounce/settling, DT/I2C IDs for `"maxim,max14656"` / `"max14656"`, and one registered supply named `"max14656"`.
- Risks/study notes: the worker ignores the return code from the block read before using the buffer; charger subtype mapping intentionally collapses several Apple/special charger signatures into generic `USB` or `USB_DCP`; the descriptor type is mutated after registration, which is unusual but deliberate here.
