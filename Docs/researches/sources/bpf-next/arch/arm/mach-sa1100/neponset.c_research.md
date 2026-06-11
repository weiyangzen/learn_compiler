# Research: sources/bpf-next/arch/arm/mach-sa1100/neponset.c

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-sa1100/neponset.c`
Neponset board driver that ioremaps daughterboard registers, creates gpio-reg-backed gpiochips, demultiplexes one parent IRQ into Ethernet/USAR/SA1111 child IRQs, and instantiates child `sa1111` and `smc91x` platform devices. Key dependencies are Assabet detection, `gpio-reg`, chained IRQ APIs, and platform-device composition; biggest risks are global singleton state (`nep`), no error checking on several gpio init calls, and delicate level-triggered IRQ looping logic.
