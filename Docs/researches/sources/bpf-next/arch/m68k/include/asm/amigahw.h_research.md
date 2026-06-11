# Research: sources/bpf-next/arch/m68k/include/asm/amigahw.h

Source group: `group-000759-0360fa175d3a`
Grouped report: `Docs/researches/groups/group-000759-0360fa175d3a_research.md`

## `sources/bpf-next/arch/m68k/include/asm/amigahw.h`
- Core Amiga hardware description header. It exposes runtime hardware-presence bookkeeping (`struct amiga_hw_present` and `AMIGAHW_*` macros), chipset clocks/sizes, large hand-laid MMIO structs for `CUSTOM` and `CIA`, Zorro-II address translation helpers, chip RAM allocation APIs, and the inline `amifb_video_off()` hardware quirk helper.
- Integration is broad: framebuffer, audio, storage, RTC, and platform setup all depend on these register/feature definitions. Risk/study note: layout correctness relies on manual padding rather than `__packed`, and direct dereference macros like `amiga_custom` assume the classic Amiga fixed MMIO mapping.
