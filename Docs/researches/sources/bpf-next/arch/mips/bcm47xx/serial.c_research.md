# Research: sources/bpf-next/arch/mips/bcm47xx/serial.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/bcm47xx/serial.c`
Purpose: instantiate platform `serial8250` ports from either SSB or BCMA discovered serial blocks. Important symbols: `uart8250_data`, `uart8250_init_ssb()`, `uart8250_init_bcma()`, `device_initcall(uart8250_init)`. Dependencies: bus globals in `bcm47xx_bus`, SSB/BCMA serial port descriptors, platform device registration. Integration: late serial driver hookup after bus selection. Risks/study notes: SSB path adds `+2` to IRQs while BCMA does not; port array caps at four usable ports plus terminator.
