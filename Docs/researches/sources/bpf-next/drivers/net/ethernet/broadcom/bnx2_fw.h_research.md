# Research: sources/bpf-next/drivers/net/ethernet/broadcom/bnx2_fw.h

Source group: `group-002404-553c4ca412c2`
Grouped report: `Docs/researches/groups/group-002404-553c4ca412c2_research.md`

## `sources/bpf-next/drivers/net/ethernet/broadcom/bnx2_fw.h`
- Purpose: static firmware/register metadata for the older `bnx2` driver, specifically per-microengine CPU register layouts used to control on-chip processors.
- Important symbols: five `static const struct cpu_reg` instances: `cpu_reg_com`, `cpu_reg_cp`, `cpu_reg_rxp`, `cpu_reg_tpat`, `cpu_reg_txp`.
- Each instance binds the same logical fields (`mode`, `state`, `gpr0`, `evmask`, `pc`, `inst`, `bp`, `spad_base`, `mips_view_base`) to processor-specific register macros such as `BNX2_RXP_CPU_MODE`.
- Configuration pattern: all processors use `state_value_clear = 0xffffff` and `mips_view_base = 0x8000000`; only the register macro family and scratch base differ.
- Dependencies: requires `struct cpu_reg` and all `BNX2_*` register macros from surrounding driver headers; this file is data-only.
- Integration role: likely consumed by common firmware/debug/load code to halt, single-step, inspect, or initialize each embedded CPU uniformly.
- Risks: hard-coded register tables are brittle against silicon variants; any mismatch between macro definitions and actual block layout would corrupt firmware control/debugging.
- Study note: this is a good example of the driver normalizing several hardware engines behind one descriptor shape instead of open-coding register access per engine.
