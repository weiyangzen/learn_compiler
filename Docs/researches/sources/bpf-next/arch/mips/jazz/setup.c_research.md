# Research: sources/bpf-next/arch/mips/jazz/setup.c

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/jazz/setup.c`
- Purpose: Jazz platform early memory/IO setup and device registration.
- Important symbols: `plat_mem_setup`, `jazz_io_resources`, serial `plat_serial8250_port` table, platform devices for SCSI (`jazz_esp`), Sonic NIC, CMOS RTC, and PC speaker.
- Dependencies/integration: installs wired TLB mappings, IO port base, optional `EISA_bus`, restart handler, preferred console, and `device_initcall` registration of platform devices.
- Risks/study notes: hardware descriptions are static and board-wide; serial clock choice differs for `CONFIG_OLIVETTI_M700`, which is easy to miss when debugging UART issues.
