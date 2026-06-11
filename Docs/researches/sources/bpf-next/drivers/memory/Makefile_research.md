# Research: sources/bpf-next/drivers/memory/Makefile

Source group: `group-002273-df6befc6695c`
Grouped report: `Docs/researches/groups/group-002273-df6befc6695c_research.md`

## `sources/bpf-next/drivers/memory/Makefile`
Purpose: build map from `CONFIG_*` symbols to objects in `drivers/memory`.

Important symbols/configuration:
- Standard `obj-$(CONFIG_...) += ...` mappings for all memory drivers in this subset.
- Conditional build of `of_memory.o` only when `CONFIG_DDR=y` and `CONFIG_OF`.
- Composite object: `ti-emif-sram-objs := ti-emif-pm.o ti-emif-sram-pm.o`.
- Generated header rule: `ti-emif-asm-offsets.h` from `emif-asm-offsets.s`; `clean-files += ti-emif-asm-offsets.h`.

Dependencies/integration:
- Mirrors `Kconfig`; build-time dependencies matter for generated PM code and subdirectories `samsung/` and `tegra/`.

Risks:
- The `ifeq ($(CONFIG_DDR),y)` condition means `of_memory.o` is excluded when `DDR=m`; that distinction matters for link/build expectations.
- Generated-offset flow is part of ABI-sensitive assembly/C integration for TI EMIF SRAM support.

Study notes:
- Good place to see which drivers are standalone objects vs multi-object composites.
