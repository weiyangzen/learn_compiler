# Research: sources/bpf-next/drivers/soc/atmel/soc.h

Source group: `group-003285-2febf5924e39`
Grouped report: `Docs/researches/groups/group-003285-2febf5924e39_research.md`

## `sources/bpf-next/drivers/soc/atmel/soc.h`
- Purpose: shared AT91/SAMA SoC identification definitions and match constants.
- Important symbols: `struct at91_soc`, `AT91_SOC()` initializer macro, prototype for `at91_soc_init()`, and the long list of CIDR/EXID constants for supported parts.
- Dependencies/config: `linux/sys_soc.h`; consumed by `soc.c`.
- Integration role: data/ABI header for the Atmel SoC identification implementation.
- Risks/study notes: this file is effectively the device-ID database; when extending support, most changes land here plus `socs[]`.
