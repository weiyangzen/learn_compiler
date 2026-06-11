# Research: sources/bpf-next/drivers/clk/mmp/clk.h

Source group: `group-001116-a1819175d503`
Grouped report: `Docs/researches/groups/group-001116-a1819175d503_research.md`

## `sources/bpf-next/drivers/clk/mmp/clk.h`
- Purpose: central internal API and data model for MMP clock drivers, exposing private clock types (`factor`, `mix`, `gate`), registration parameters, the `mmp_clk_unit`, and PM-domain helpers.
- Important symbols: macros `MMP_CLK_BITS_*`, `DEFINE_MIX_REG_INFO`, parameter structs like `mmp_param_gate_clk`, `mmp_param_pll_clk`, and `MMP_PM_DOMAIN_NO_DISABLE`.
- Dependencies/integration: included by nearly every MMP clock source; also forwards declarations for reset/power helpers implemented in sibling files.
- Risks/study notes: ABI here is internal to the driver subtree, but many tables store mutable `char *name` rather than `const char *`; several helper APIs assume IDs of `0` mean “don’t export/store”.
