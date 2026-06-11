# Research: sources/bpf-next/drivers/clk/renesas/r9a06g032-clocks.c

Source group: `group-001164-fe2f00bda19d`
Grouped report: `Docs/researches/groups/group-001164-fe2f00bda19d_research.md`

## `sources/bpf-next/drivers/clk/renesas/r9a06g032-clocks.c`
- Purpose: full clock/sysctrl driver for R9A06G032. It describes the SoC clock tree in `r9a06g032_clocks[]`, registers clocks with the common clock framework, exposes one DMAMUX helper, sets USB host/device mode, installs restart handling, and creates a simple PM domain provider.
- Important symbols: compact register encoders `struct regbit` and `RB()`, per-clock descriptor `struct r9a06g032_clkdesc`, clock kinds `K_GATE/K_FFC/K_DIV/K_BITSEL/K_DUALGATE`, and the large descriptor table that mixes fixed-factor, divider, normal gate, UART selector, and UART dual-gate entries.
- Runtime logic: `clk_rdesc_set/get()` abstract raw bit access; `r9a06g032_clk_gate_set()` implements the SoC-specific enable sequence (gate, deassert reset, `udelay(5)`, set `ready`, clear `midle`); dividers use `recalc/determine/set_rate`; UARTs use a two-layer model with `bitsel` plus `dualgate` to switch both parent and active gate.
- Dependencies/integration: uses Linux CCF, OF clock provider APIs, generic PM domains, `pm_clk_*`, restart/sys-off, and DT binding IDs from `dt-bindings/clock/r9a06g032-sysctrl.h`. `sysctrl_priv` backs exported `r9a06g032_sysctrl_set_dmamux()`.
- Risks/study notes: ordering in `r9a06g032_clocks[]` matters because parents are resolved from earlier registrations and UART dual-gates depend on prior `K_BITSEL` entries; some registrations return `NULL` on failure but probe does not visibly abort per-clock; divider programming sets bit 31 and does not wait for hardware completion; the UART/P2 divider “hack” intentionally refuses retuning shared clocks.
