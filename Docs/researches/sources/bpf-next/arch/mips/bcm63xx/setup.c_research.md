# Research: sources/bpf-next/arch/mips/bcm63xx/setup.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/bcm63xx/setup.c`
Purpose: late BCM63xx platform setup for memory registration, reboot/halt, `/proc/cpuinfo` system string, timer frequency, and device registration. Important symbols: `bcm63xx_machine_reboot()`, `get_system_type()`, `plat_mem_setup()`, `bcm63xx_register_devices()`. Dependencies: memory size from CPU init, board setup, GPIO init, watchdog/PLL reset path. Integration: ties early PROM/CPU/board init into normal Linux arch callbacks. Risks/study notes: reboot path contains BCM6348 A1-specific reset-vector fallback; external IRQs are masked/cleared manually before reset.
