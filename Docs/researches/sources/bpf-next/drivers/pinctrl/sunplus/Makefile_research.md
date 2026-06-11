# Research: sources/bpf-next/drivers/pinctrl/sunplus/Makefile

Source group: `group-003062-5d27416af0b3`
Grouped report: `Docs/researches/groups/group-003062-5d27416af0b3_research.md`

## `sources/bpf-next/drivers/pinctrl/sunplus/Makefile`
- Purpose: Kbuild glue for the Sunplus pinctrl subtree.
- Important configuration: `obj-$(CONFIG_PINCTRL_SPPCTL) += sppinctrl.o` builds a composite object, and `sppinctrl-objs := sppctl.o sppctl_sp7021.o` splits generic runtime logic from SP7021-specific pin/function tables.
- Dependencies: `sppctl.o` depends on data symbols declared in `sppctl.h` and defined in `sppctl_sp7021.o`.
- Integration role: makes the driver a two-object unit under one config knob.
- Risks: table/layout mismatches between `sppctl.o` and `sppctl_sp7021.o` are link-time compatible but can still be runtime-invalid because the interface is raw extern data, not typed registration callbacks.
- Study notes: this partitioning mirrors the STM32 pattern conceptually: one file is behavior, another is SoC pin metadata.
