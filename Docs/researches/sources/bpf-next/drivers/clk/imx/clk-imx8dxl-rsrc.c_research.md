# Research: sources/bpf-next/drivers/clk/imx/clk-imx8dxl-rsrc.c

Source group: `group-001104-c9ade6c2753b`
Grouped report: `Docs/researches/groups/group-001104-c9ade6c2753b_research.md`

## `sources/bpf-next/drivers/clk/imx/clk-imx8dxl-rsrc.c`
- Purpose: data-only resource table for the SCU-backed i.MX8DXL clock layer.
- Important symbols/config: `imx8dxl_clk_scu_rsrc_table[]` lists SCU resource IDs and is explicitly documented as needing ascending sort order; `imx_clk_scu_rsrc_imx8dxl` packages the pointer plus count for other code.
- Dependencies: `dt-bindings/firmware/imx/rsrc.h` supplies the `IMX_SC_R_*` constants; `clk-scu.h` supplies `struct imx_clk_scu_rsrc_table`.
- Integration role: this file does not register clocks itself; it provides the resource inventory another SCU clock driver can iterate to expose per-resource clocks.
- Risks and study notes: correctness depends entirely on manual table contents and ordering, with no visible validation beyond `ARRAY_SIZE`; this is a good anchor file when tracing which DXL resources are intended to participate in SCU clock registration.
