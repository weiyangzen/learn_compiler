# Research: sources/bpf-next/drivers/crypto/Makefile

Source group: `group-001220-c29cdceeed87`
Grouped report: `Docs/researches/groups/group-001220-c29cdceeed87_research.md`

## `sources/bpf-next/drivers/crypto/Makefile`
- Purpose: Build manifest for hardware crypto drivers and subdirectories.
- Important symbols/config: `obj-$(CONFIG_CRYPTO_DEV_...)` lines map config symbols to objects or subdirs; some trees are unconditional `obj-y` (`stm32/`, `inside-secure/`, `xilinx/`, `intel/`, etc.).
- Dependencies: Kconfig symbols choose which drivers are compiled.
- Integration role: binds the `drivers/crypto` subtree into the kernel build, including `allwinner/` and individual legacy drivers.
- Risks/study notes: comments show ordering-sensitive cases, e.g. Atmel I2C before dependent modules due to `__init` ordering.
