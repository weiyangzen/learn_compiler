# Research: sources/bpf-next/drivers/clk/imx/clk-imx31.c

Source group: `group-001102-5811ec87ec24`
Grouped report: `Docs/researches/groups/group-001102-5811ec87ec24_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-imx31.c`
Purpose: i.MX31 clock tree bring-up, building PLL roots, muxed/derived bus/peripheral clocks, and CGR-based gates using `imx_clk_gate2()`. `_mx31_clocks_init()` also sets some default parents and enables critical support clocks.
Dependencies/integration: uses SoC revision helpers, common i.MX constructors, and registers a onecell DT provider. Consumers include CPU, USB, CSI, SDHC, UART, and IPU domains.
Risks/study notes: some clocks are enabled temporarily or permanently for boot/runtime reasons (`emi_gate`, `iim_gate`), which encodes assumptions outside pure topology. There is no explicit error handling during construction; missing registrations would surface later through `imx_check_clocks()`.
