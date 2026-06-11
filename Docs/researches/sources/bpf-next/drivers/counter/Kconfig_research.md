# Research: sources/bpf-next/drivers/counter/Kconfig

Source group: `group-001213-6160f8c4c799`
Grouped report: `Docs/researches/groups/group-001213-6160f8c4c799_research.md`

## `sources/bpf-next/drivers/counter/Kconfig`
Kconfig menu for the Generic Counter subsystem and its drivers. It defines hidden `I8254` support plus visible `COUNTER`, then gates multiple counter/capture drivers including `104_QUAD_8`, `INTERRUPT_CNT`, `STM32_*`, `TI_*`, `INTEL_QEP`, and others with architecture and dependency constraints such as `REGMAP_MMIO`, `ISA_BUS_API`, or `HAS_IOMEM`. Integration role is build-time feature selection for the entire counter stack. Study note: `104_QUAD_8` documents operational semantics directly in help text, including preset/ceiling behavior and module parameters, which is useful context for interpreting the driver.
