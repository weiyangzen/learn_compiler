# Research: sources/bpf-next/drivers/clk/hisilicon/clk-hi6220.c

Source group: `group-001102-5811ec87ec24`
Grouped report: `Docs/researches/groups/group-001102-5811ec87ec24_research.md`

## `sources/bpf-next/drivers/clk/hisilicon/clk-hi6220.c`
Purpose: full Hi6220 clock tree description split across AO, sysctrl, media, pmctrl, and acpu-sctrl domains. It encodes fixed roots, fixed factors, muxes, gates, and Hi6220-specific dividers, then registers each domain early through `CLK_OF_DECLARE(_DRIVER)`.
Dependencies/integration: depends on `dt-bindings/clock/hi6220-clock.h`, common clock framework, and local helpers including `hi6220_clk_register_divider()` for the SoC-specific divider semantics. Consumers see separate DT providers for each compatible block rather than one platform driver.
Risks/study notes: registration is mostly fire-and-forget; some helper calls continue on individual failures, so partial trees are possible. Naming is important because many later clocks depend on parent strings defined here; there is also a mix of critical/ignore-unused flags that encode boot assumptions and may affect power management if altered.
