# Research: sources/bpf-next/drivers/clk/imx/clk.c

Source group: `group-001106-5e0fd25eddf2`
Grouped report: `Docs/researches/groups/group-001106-5e0fd25eddf2_research.md`

## `sources/bpf-next/drivers/clk/imx/clk.c`
- Common i.MX clock helpers and exported state: `imx_ccm_lock`, `mcore_booted`, unregister/check helpers, MMDC handshake masking, fixed-clock acquisition from DT with fallback, `imx_cscmr1_fixup()`, and non-module UART clock retention for `earlycon`/`earlyprintk`.
- Serves as shared glue for SoC clock drivers in this subtree; notable study points are the DT fallback path (`/clocks/<name>` or synthesized fixed clock), the CSCMR1 XOR quirk for odd divider encodings, and the early UART path that intentionally keeps boot console clocks enabled until `late_initcall_sync()`.
