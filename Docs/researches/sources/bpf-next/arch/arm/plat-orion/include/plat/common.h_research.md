# Research: sources/bpf-next/arch/arm/plat-orion/include/plat/common.h

Source group: `group-000717-3980041ce5a4`
Grouped report: `Docs/researches/groups/group-000717-3980041ce5a4_research.md`

## `sources/bpf-next/arch/arm/plat-orion/include/plat/common.h`
Purpose: prototypes for the common Orion device-registration helpers in `common.c`.

Important symbols/configuration: public `orion_*_init()` entry points for UARTs, RTC, GE, I2C, SPI, XOR, EHCI, SATA, crypto, and clockdev support.

Dependencies: forward declaration of `struct mv_sata_platform_data`, imported ethernet and EHCI platform headers, and `struct clk`.

Integration role: shared machine code includes this header to register peripherals without depending on `common.c` internals.

Risks: the include guard is broken as shown: it has `#ifndef __PLAT_COMMON_H` but never `#define __PLAT_COMMON_H`. Re-inclusion protection therefore does not work and could cause duplicate declarations or header-order fragility.

Study notes: the API surface mirrors the concrete singleton devices in `common.c`; it is an init-time BSP interface, not a runtime service layer.
