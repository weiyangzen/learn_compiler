# Research: sources/bpf-next/arch/m68k/coldfire/device.c

Source group: `group-000754-099e53657a8a`
Grouped report: `Docs/researches/groups/group-000754-099e53657a8a_research.md`

## `sources/bpf-next/arch/m68k/coldfire/device.c`
Common platform-device enumerator for ColdFire SoCs: UARTs, FEC Ethernet, QSPI, I2C, eDMA, eSDHC, and FlexCAN. Core symbols are the many `platform_device`/`resource` tables plus QSPI chip-select GPIO callbacks (`mcf_cs_setup/select/deselect`) and `mcf_init_devices()`; it depends on SoC register macros from `mcfsim.h`, GPIO, DMA slave maps, and driver-specific platform-data headers. Integration role is central device registration shared across SoCs; risks are compile-time shape changes via `#ifdef`, hard-coded resource/IRQ maps, and manual pin/IRQ setup that can drift from actual silicon variants.
