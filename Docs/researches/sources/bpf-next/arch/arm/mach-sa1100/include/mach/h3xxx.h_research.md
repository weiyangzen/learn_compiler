# Research: sources/bpf-next/arch/arm/mach-sa1100/include/mach/h3xxx.h

Source group: `group-000711-375ec5f79373`
Grouped report: `Docs/researches/groups/group-000711-375ec5f79373_research.md`

## `sources/bpf-next/arch/arm/mach-sa1100/include/mach/h3xxx.h`
Defines memory windows, GPIO numbers, and EGPIO lines for iPAQ H3100/H3600 class machines, plus `h3xxx_map_io()`/`h3xxx_mach_init()` prototypes. It depends on `hardware.h` for `GPIO_MAX` and SA1100 chip-select constants, and the main study point is the split between shared H3XXX EGPIO lines and H3600-only extensions.
