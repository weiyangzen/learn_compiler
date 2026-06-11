# Research: sources/bpf-next/arch/powerpc/include/asm/cpm1.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/cpm1.h`
Purpose: large hardware definition header for MPC8xx CPMv1 communication processor blocks, parameter RAM layouts, events, clock routing, GPIO/pin setup, and helper declarations. It is effectively a register/ABI map for CPM1 peripherals.
Key symbols/config: command register fields (`CPM_CR_*`), parameter RAM offsets (`PROFF_*`), descriptor structs (`smc_uart_t`, `sccp_t`, `scc_enet_t`, `scc_uart_t`, `iic_t`, `rt_pram_t`), event/status bits, `cpm_setbrg()`, `cpm1_set_pin()`, `cpm1_clk_setup()`, GPIO helpers.
Integration/risk/study: This file is dense hardware contract surface; struct field order and constant values must match silicon/manuals exactly. The many overlapping use-cases for SCC/SMC modes and parameter RAM offsets are the main complexity.
