# Research: sources/bpf-next/arch/arm/plat-orion/Makefile

Source group: `group-000717-3980041ce5a4`
Grouped report: `Docs/researches/groups/group-000717-3980041ce5a4_research.md`

## `sources/bpf-next/arch/arm/plat-orion/Makefile`
Purpose: build rules for legacy Marvell Orion ARM platform support.

Important symbols/configuration: `ccflags-y := -I$(src)/include` injects the platform-local include directory; `obj-$(CONFIG_PLAT_ORION_LEGACY)` pulls in `irq.o pcie.o time.o common.o mpp.o`; `orion-gpio-$(CONFIG_GPIOLIB) += gpio.o` makes GPIO support conditional on gpiolib.

Dependencies: Kbuild config symbols `CONFIG_PLAT_ORION_LEGACY` and `CONFIG_GPIOLIB`.

Integration role: defines the compilation unit boundary for the shared Orion platform layer used by multiple machine directories.

Risks: `gpio.o` disappears entirely without `CONFIG_GPIOLIB`, so any code assuming Orion GPIO helpers exist must already be config-gated.

Study notes: this file tells you the platform subset’s effective implementation surface: clocks/devices (`common.c`), GPIO/IRQ glue, PCIe, MPP, and timer support.
