# Research: sources/bpf-next/arch/xtensa/platforms/xt2000/include/platform/serial.h

Source group: `group-000959-6926c6a59aea`
Grouped report: `Docs/researches/groups/group-000959-6926c6a59aea_research.md`

## `sources/bpf-next/arch/xtensa/platforms/xt2000/include/platform/serial.h`
- Purpose: DUART constants for XT2000.
- Important symbols/config: interrupt lines `DUART16552_1_INTNUM`/`_2_INTNUM`, MMIO bases `DUART16552_1_ADDR`/`_2_ADDR`, crystal frequency `DUART16552_XTAL_FREQ`, and derived `BASE_BAUD`.
- Dependencies: Xtensa core IRQ macros plus `<asm/io.h>` MMIO addressing.
- Integration role: feeds `plat_serial8250_port` setup in `setup.c`.
- Study note: address order is channel 1 at `+0x20`, channel 2 at base; endianness adjustments happen in `setup.c`, not here.
