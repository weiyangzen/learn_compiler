# Research: sources/bpf-next/drivers/clk/renesas/rcar-cpg-lib.c

Source group: `group-001164-fe2f00bda19d`
Grouped report: `Docs/researches/groups/group-001164-fe2f00bda19d_research.md`

## `sources/bpf-next/drivers/clk/renesas/rcar-cpg-lib.c`
- Purpose: shared helper library for R-Car CPG implementations, mainly around register RMW, PM notifiers, and composite SD/RPC clock registration.
- Important symbols: global `cpg_lock`; `cpg_reg_modify()` for serialized bit updates; `cpg_simple_notifier_*()` saves/restores one register across suspend/resume; registration helpers `cpg_sdh_clk_register`, `cpg_sd_clk_register`, `cpg_rpc_clk_register`, `cpg_rpcd2_clk_register`.
- Dependencies/integration: used by `rcar-gen3-cpg.c` and `rcar-gen4-cpg.c`; relies directly on common clock framework composite/divider/gate APIs and raw PM notifier chains.
- Behavioral notes: `cpg_sdh_div_table` intentionally contains “recommended” and “broken firmware” encodings; `cpg_rpc_clk_register()` combines divider+gate under one notifier because both RPC/RPCD2 share `RPCCKCR`.
- Risks/study notes: suspend/resume restore is blind writeback of saved register value, so it assumes no other agent legitimately changed the register while suspended.
