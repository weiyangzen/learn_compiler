# Research: sources/bpf-next/arch/arm64/boot/dts/xilinx/Makefile

Source group: `group-000725-a5f350a3956c`
Grouped report: `Docs/researches/groups/group-000725-a5f350a3956c_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/xilinx/Makefile`
Purpose: Xilinx/AMD ZynqMP and Versal Net DT/DTBO build manifest. It includes many base board DTBs and numerous composed carrier/module overlay application tests.

Important symbols/configuration: regular `dtb-$(CONFIG_ARCH_ZYNQMP)` lines for base boards and `<name>-dtbs := base.dtb overlay.dtbo` lines for composed K24/K26 starter-kit combinations. Integration role is similar to other vendor Makefiles: build inventory plus validation of overlay stacking for SOM/carrier pairings.

Risks/study notes: many productized names differ only by small suffixes (`sm` vs `smk`, `kv` vs `kr`, revA/revB), so typo risk is real. This file is a good example of overlay composition used to represent modular hardware ecosystems.
