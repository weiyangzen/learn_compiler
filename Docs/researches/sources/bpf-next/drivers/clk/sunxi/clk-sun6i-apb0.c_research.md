# Research: sources/bpf-next/drivers/clk/sunxi/clk-sun6i-apb0.c

Source group: `group-001190-0d2df76a3dcc`
Grouped report: `Docs/researches/groups/group-001190-0d2df76a3dcc_research.md`

## `sources/bpf-next/drivers/clk/sunxi/clk-sun6i-apb0.c`
Registers the A31 APB0 clock as a simple divider-table clock with a non-power-of-two encoding where register values `0` and `1` both mean divide-by-2. The key configuration is `sun6i_a31_apb0_divs[]`; probe fetches parent/name from DT, maps resource 0, registers `clk_register_divider_table()`, and publishes a simple OF provider. Integration-wise this is the root APB0 divisor feeding the gate driver above; the main study note is the duplicated divide-by-2 encoding, which is why a raw power-of-two divider cannot be used.
