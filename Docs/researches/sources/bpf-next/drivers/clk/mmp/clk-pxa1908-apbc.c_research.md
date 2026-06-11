# Research: sources/bpf-next/drivers/clk/mmp/clk-pxa1908-apbc.c

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mmp/clk-pxa1908-apbc.c`
- Purpose: platform driver for the PXA1908 APBC block, registering APB peripheral clocks local to that controller.
- Important symbols: table-driven APBC gate/mux definitions; helper-created shared parent gates `pwm01_apb_share` and `pwm23_apb_share`; explicit `mmp_clk_register_apbc("swjtag", ...)` for a nonstandard SWJTAG clock.
- Dependencies/integration: DT compatible `"marvell,pxa1908-apbc"`; depends on external root clocks such as `pll1_117`, `pll1_d48`, `uart_pll`, `pll1_32`, and the library helper `mmp_clk_register_apbc()` defined elsewhere.
- Risks/study notes: APBC clock count is small (`19`) and many intermediate clocks are unnamed in the onecell table; correctness of shared PWM gating relies on side effects across multiple APBC registers.
