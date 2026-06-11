# Research: sources/bpf-next/drivers/clk/versatile/clk-icst.h

Source group: `group-001195-2f5b63a5840c`
Grouped report: `Docs/researches/groups/group-001195-2f5b63a5840c_research.md`

## `sources/bpf-next/drivers/clk/versatile/clk-icst.h`
Public interface for the ICST wrapper. It defines `enum icst_control_type`, `struct clk_icst_desc` (params plus VCO/lock offsets), and exports `icst_clk_register()` / `icst_clk_setup()`. Integration role: platform drivers supply only the parameter descriptor and control style; the generic code handles rate math and programming.
