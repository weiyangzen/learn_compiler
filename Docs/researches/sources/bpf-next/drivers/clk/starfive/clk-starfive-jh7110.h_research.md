# Research: sources/bpf-next/drivers/clk/starfive/clk-starfive-jh7110.h

Source group: `group-001184-0ab927903c09`
Grouped report: `Docs/researches/groups/group-001184-0ab927903c09_research.md`

## `sources/bpf-next/drivers/clk/starfive/clk-starfive-jh7110.h`
- Purpose: small shared header for JH7110-specific clock domain drivers.
- Important symbols/configuration: `struct jh7110_top_sysclk` and `jh7110_reset_controller_register()`.
- Dependencies/integration: included by SYS/AON/ISP/VOUT/STG drivers to share top-clock bulk state and reset auxiliary-device registration.
- Risks/study notes: minimal surface; most behavior lives in `clk-starfive-jh7110-sys.c`.
