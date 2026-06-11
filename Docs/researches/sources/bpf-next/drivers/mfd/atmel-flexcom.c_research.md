# Research: sources/bpf-next/drivers/mfd/atmel-flexcom.c

Source group: `group-002285-b5147f67f960`
Grouped report: `Docs/researches/groups/group-002285-b5147f67f960_research.md`

## `sources/bpf-next/drivers/mfd/atmel-flexcom.c`
- Purpose: platform MFD for Atmel Flexcom blocks that multiplex one physical block into USART/SPI/TWI mode.
- Important symbols: `struct atmel_flexcom`, mode register constants/macros, `atmel_flexcom_probe()`, resume hook `atmel_flexcom_resume_noirq()`.
- Dependencies/config: DT property `atmel,flexcom-mode`, I/O memory, one clock, child population through `devm_of_platform_populate()`.
- Integration role: probe reads desired mode, enables the clock briefly, programs `FLEX_MR`, disables the clock, then populates subdevices from child DT nodes; resume replays the mode register before children resume.
- Risks: only validates a narrow mode range; driver assumes programming the mode once is sufficient until suspend/resume.
- Study notes: key hardware rule is that only the selected serial function becomes clocked and register-accessible.
