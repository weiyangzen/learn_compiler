# Research: sources/bpf-next/drivers/thermal/ti-soc-thermal/Kconfig

Source group: `group-003368-f77714e8f2b3`
Grouped report: `Docs/researches/groups/group-003368-f77714e8f2b3_research.md`

## `sources/bpf-next/drivers/thermal/ti-soc-thermal/Kconfig`
- Purpose: Kconfig surface for TI SoC thermal support, splitting generic bandgap support from SoC-family-specific enable flags.
- Important configuration: `TI_SOC_THERMAL` is the top-level tristate; `TI_THERMAL` enables generic thermal-framework bindings; per-SoC bools are `OMAP3_THERMAL`, `OMAP4_THERMAL`, `OMAP5_THERMAL`, `DRA752_THERMAL`.
- Dependencies: all family options depend on `TI_SOC_THERMAL`; architecture gating is explicit (`ARCH_OMAP3`, `ARCH_OMAP4`, `SOC_OMAP5`, `SOC_DRA7XX`) with `COMPILE_TEST` escape hatches.
- Integration role: controls which data tables and driver code are compiled and which OF matches become meaningful.
- Risks: `OMAP3_THERMAL` help explicitly says “Say 'N' here” because hardware is inaccurate; enabling it anyway is supported but discouraged.
- Study notes: `TI_THERMAL` is separate from `TI_SOC_THERMAL`, so the low-level bandgap driver can build without the generic thermal framework glue.
