# Research: sources/bpf-next/arch/arm/mach-rockchip/headsmp.S

Source group: `group-000709-778c7643123b`
Grouped report: `Docs/researches/groups/group-000709-778c7643123b_research.md`

## `sources/bpf-next/arch/arm/mach-rockchip/headsmp.S`
Defines `rockchip_secondary_trampoline`, which just loads `pc` from a 4-byte slot (`rockchip_boot_fn`), and marks the trampoline end for size calculation. Integration-wise this blob is copied to SRAM by `platsmp.c`; the code is minimal by design because it must run from on-chip SRAM/boot ROM paths.
