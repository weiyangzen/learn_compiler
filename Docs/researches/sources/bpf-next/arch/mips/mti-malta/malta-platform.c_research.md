# Research: sources/bpf-next/arch/mips/mti-malta/malta-platform.c

Source group: `group-000794-8bf78340021e`
Grouped report: `Docs/researches/groups/group-000794-8bf78340021e_research.md`

## `sources/bpf-next/arch/mips/mti-malta/malta-platform.c`
- Purpose: registers Malta platform devices, mainly UARTs.
- Important symbols/config: `uart8250_data[]` defines two SuperIO UARTs and one CBUS UART with endianness-sensitive `iotype`; `malta_uart8250_device` is registered from `malta_add_devices()` via `device_initcall`.
- Dependencies/integration: plugs Malta serial devices into generic `serial8250` platform support.
- Risks/study notes: ordering is deliberate so the CBUS UART does not become `ttyS0`. The CBUS UART clock is doubled versus the standard ports.
