# Research: sources/bpf-next/drivers/clk/renesas/rcar-cpg-lib.h

Source group: `group-001164-fe2f00bda19d`
Grouped report: `Docs/researches/groups/group-001164-fe2f00bda19d_research.md`

## `sources/bpf-next/drivers/clk/renesas/rcar-cpg-lib.h`
- Purpose: public header for the small R-Car CPG helper library.
- Important symbols: exported `cpg_lock`, `struct cpg_simple_notifier`, `cpg_reg_modify()`, notifier registration helper, and four clock registration entry points for SDH/SD/RPC/RPCD2.
- Dependencies/integration: consumed by R-Car generation-specific CPG drivers; no policy, only declarations and the notifier struct layout.
- Study notes: useful as the minimal contract between generic helper code and Gen3/Gen4 implementations.
