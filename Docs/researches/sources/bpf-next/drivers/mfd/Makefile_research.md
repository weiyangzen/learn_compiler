# Research: sources/bpf-next/drivers/mfd/Makefile

Source group: `group-002284-e4510d47e2e8`
Grouped report: `Docs/researches/groups/group-002284-e4510d47e2e8_research.md`

## `sources/bpf-next/drivers/mfd/Makefile`
- Purpose: object composition for MFD drivers.
- Important symbols/configuration: `88pm860x-objs := 88pm860x-core.o 88pm860x-i2c.o` builds PM860x as a multi-object module; `obj-$(CONFIG_MFD_88PM800) += 88pm800.o 88pm80x.o` and `obj-$(CONFIG_MFD_88PM805) += 88pm805.o 88pm80x.o` share the common `88pm80x.o`; `obj-$(CONFIG_MFD_88PM886_PMIC) += 88pm886.o`; generic infrastructure is enabled with `obj-$(CONFIG_MFD_CORE) += mfd-core.o`.
- Dependencies: mirrors the Kconfig symbols and exposes which helpers are linked directly into each logical driver.
- Integration role: shows that PM800/PM805 each get their own top-level object plus the shared 88PM80x helper, while PM860x is a single composed object.
- Risks: shared helper objects such as `88pm80x.o` and `abx500-core.o` mean bugs in common code propagate across multiple drivers.
- Study notes: for this subset, build composition explains the split between family-specific core files and generic low-level helpers.
