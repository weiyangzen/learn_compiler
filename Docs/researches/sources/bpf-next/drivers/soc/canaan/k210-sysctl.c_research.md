# Research: sources/bpf-next/drivers/soc/canaan/k210-sysctl.c

Source group: `group-003286-74b610b5932a`
Grouped report: `Docs/researches/groups/group-003286-74b610b5932a_research.md`

## `sources/bpf-next/drivers/soc/canaan/k210-sysctl.c`
- Purpose: platform driver plus early SoC init hook for the Kendryte K210 system controller, mainly to ensure clock initialization happens early enough for SRAM use.
- Important symbols: `k210_sysctl_probe()` enables the bus clock and populates child devices; `k210_soc_early_init()` ioremaps fixed physical SYSCTL base `0x50440000`, calls `k210_clk_early_init()`, then unmaps; `builtin_platform_driver()` and `SOC_EARLY_INIT_DECLARE()` register both phases.
- Dependencies/integration: depends on common clock framework, DT compatible `canaan,k210-sysctl`, and the external `k210_clk_early_init()` helper from `<soc/canaan/k210-sysctl.h>`.
- Risks: early init uses hardcoded MMIO base/size instead of DT; probe enables the clock but visible code never disables it, implying permanent enablement is expected.
- Study notes: this file has two lifecycles: fixed-address early clock bring-up and later DT-driven child population.
