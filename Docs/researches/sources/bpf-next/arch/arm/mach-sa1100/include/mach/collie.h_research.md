# Research: sources/bpf-next/arch/arm/mach-sa1100/include/mach/collie.h

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-sa1100/include/mach/collie.h`
Collie handheld board header defining Scoop GPIO offsets, regular GPIO numbering, IRQ aliases, and Toshiba/UCB frontend GPIOs. It depends on `hardware.h` plus external Scoop/UCB macros, and its integration role is board glue for gpiolib/direct register users; risk is mixed numbering domains (`gpiolib` numbers vs `GPIO_GPIO()` masks) that are easy to confuse.
