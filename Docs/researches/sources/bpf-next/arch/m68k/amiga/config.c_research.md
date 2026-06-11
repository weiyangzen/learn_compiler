# Research: sources/bpf-next/arch/m68k/amiga/config.c

Source group: `group-000753-96d83a49e49c`
Grouped report: `Docs/researches/groups/group-000753-96d83a49e49c_research.md`

## `sources/bpf-next/arch/m68k/amiga/config.c`
- Purpose: main Amiga platform detection, bootinfo parsing, machine-hook installation, timer setup, reset path, debug console support, and `/proc` hardware reporting.
- Important symbols: global exported hardware descriptors (`amiga_eclock`, `amiga_colorclock`, `amiga_chipset`, `amiga_hw_present`, etc.), `amiga_parse_bootinfo()`, `config_amiga()`, `amiga_sched_init()`, `amiga_reset()`, and early `debug=` handlers.
- Dependencies: extensive ties to bootinfo formats, Zorro autoconfig, platform hooks in `machdep`, CIA/chip RAM/sound subsystems, and clocksource/console APIs.
- Integration role: this is the central Amiga BSP; it enumerates hardware, sets resources, installs IRQ/timer/reset/beep hooks, initializes allocators, and optionally registers debugging consoles backed by chip RAM or serial.
- Risks/study notes: very broad file with many hardware-specific assumptions. The reset path contains distinct MMU teardown sequences for 040/060 vs 020/030. Several early debug modes steal chip RAM or directly touch serial/custom registers, so they materially alter boot-time state.
