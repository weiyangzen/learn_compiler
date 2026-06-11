# Research: sources/bpf-next/arch/mips/rb532/Makefile

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/rb532/Makefile`
- Purpose: build manifest for RB532 board support.
- Key symbols/configuration: always builds `irq.o time.o setup.o prom.o gpio.o devices.o`; `serial.o` is conditional on `CONFIG_SERIAL_8250_CONSOLE`.
- Dependencies/integration: the object list shows RB532 bring-up is split into PROM, IRQ, GPIO, device registration, timing, and setup layers.
- Risks/study notes: `serial.o` being console-gated means early UART support differs depending on console config, while the platform `serial8250` device still exists in `devices.c`.
