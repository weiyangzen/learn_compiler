# Research: sources/bpf-next/drivers/clk/imx/clk-scu.c

Source group: `group-001105-3168e0f97c48`
Grouped report: `Docs/researches/groups/group-001105-3168e0f97c48_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-scu.c`
- Purpose: core infrastructure for SCU firmware-managed clocks on i.MX8 SCFW platforms, including RPC-backed clock ops, pseudo-devices, power-domain attach, and GPR-based clocks.
- Important symbols: global SCU state (`ccm_ipc_handle`, `pd_np`, `rsrc_table`, `imx_scu_clks[]`), structs `clk_scu`/`clk_gpr_scu`/`imx_scu_clk_node`, RPC message structs, `imx_clk_scu_init()`, `imx_clk_scu_alloc_dev()`, `__imx_clk_scu()`, `__imx_clk_gpr_scu()`.
- Dependencies: SCFW IPC APIs (`imx_scu_call_rpc`, `imx_sc_misc_*`, `imx_sc_rm_is_resource_owned`), runtime PM/genpd, `arm_smccc` for CPU frequency changes through ATF, Linux clock framework.
- Integration role: foundational layer used by `clk-imx8qxp.c`, resource tables, and LPCG/GPR helpers to expose firmware clocks as CCF clocks and providers.
- Risks/study notes: lookup/filter behavior depends on sorted resource tables and ownership checks; comments note clock state may disappear when power domains go off, hence `CLK_GET_RATE_NOCACHE`; `imx_clk_scu_unregister()` frees list entries even though nodes may have been allocated in different paths, so lifecycle is subtle.
