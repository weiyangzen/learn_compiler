# Research: sources/bpf-next/drivers/clk/renesas/clk-mstp.c

Source group: `group-001162-7eba49297c5c`
Grouped report: `Docs/researches/groups/group-001162-7eba49297c5c_research.md`

## `sources/bpf-next/drivers/clk/renesas/clk-mstp.c`
Purpose: generic Renesas MSTP module-stop clock library plus PM-domain attachment helpers.

- Important symbols: `struct mstp_clock_group`, `struct mstp_clock`; `cpg_mstp_clock_endisable()` handles stop-bit writes and status polling; `cpg_mstp_clocks_init()` builds a onecell provider from DT; `cpg_mstp_add_clk_domain()` creates an always-on genpd whose attach hook wires PM clocks.
- Dependencies: CCF, OF, IO polling, PM clock helpers, generic PM domains.
- Integration role: core infrastructure for many Renesas SoCs where module clocks are controlled by stop registers and consumers need PM-clock integration.
- Risks: memory allocated during OF init is intentionally leaked for lifetime of system; 8-bit vs 32-bit register width must match compatible exactly; PM-domain provider state is stored in single global initdata pointers, so only one domain is handled by this helper instance.
- Study notes: key library file for understanding Renesas clock/power integration; many SoC drivers call `cpg_mstp_add_clk_domain(np)` after publishing clocks.
