# Research: sources/bpf-next/arch/m68k/atari/config.c

Source group: `group-000753-96d83a49e49c`
Grouped report: `Docs/researches/groups/group-000753-96d83a49e49c_research.md`

## `sources/bpf-next/arch/m68k/atari/config.c`
- Purpose: main Atari platform detection, bootinfo parsing, machine-hook setup, reset path, hardware resource registration, and optional platform device creation.
- Important symbols: exported globals `atari_mch_cookie`, `atari_hw_present`, `atari_switches`; `atari_parse_bootinfo()`, `config_atari()`, `atari_reset()`, `atari_get_model()`, `atari_get_hardware_list()`, and `atari_platform_init()`.
- Dependencies: wide set of Atari hardware register blocks, RTC/sound/timer/IRQ helpers, ST-RAM allocator, and optional EtherNAT/EtherNEC/IDE/SCSI platform devices.
- Integration role: this is the central Atari BSP, analogous to `config_amiga()`.
- Risks/study notes: hardware detection uses many probe writes/reads and DTACK assumptions. Reset path relies on executing after MMU teardown and hardcoded physical fallback addresses for some machines. `switches=` early param directly changes ACIA and PSG pin state very early.
