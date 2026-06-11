# Research: sources/bpf-next/drivers/i3c/master/ast2600-i3c-master.c

Source group: `group-001918-a52d863ee8c6`
Grouped report: `Docs/researches/groups/group-001918-a52d863ee8c6_research.md`

## `sources/bpf-next/drivers/i3c/master/ast2600-i3c-master.c`
- Purpose: ASPEED AST2600 platform wrapper around the generic DesignWare I3C driver.
- Important symbols/config: AST2600 global-register macros, `sda-pullup-ohms` handling, and the `set_dat_ibi` workaround that forces PEC on IBIs with payloads.
- Dependencies: `syscon`/`regmap`, OF phandle `"aspeed,global-regs"`, `dw-i3c-master.h`, and the common DW probe/remove helpers.
- Integration role: supplies `dw_i3c_platform_ops` to perform AST2600-specific global initialization and DAT-entry mutation before delegating all controller logic to the DW implementation.
- Risks: the PEC workaround intentionally truncates one byte from IBI payloads; invalid pull-up values are diagnosed but probe continues into `dw_i3c_common_probe()`; operation depends on a separate syscon exposing AST2600 global registers.
- Study notes: this file is small because almost all protocol handling lives in the shared DW backend.
