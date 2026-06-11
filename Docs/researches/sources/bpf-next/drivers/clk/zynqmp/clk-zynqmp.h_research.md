# Research: sources/bpf-next/drivers/clk/zynqmp/clk-zynqmp.h

Source group: `group-001196-e48083d682e5`
Grouped report: `Docs/researches/groups/group-001196-e48083d682e5_research.md`

## `sources/bpf-next/drivers/clk/zynqmp/clk-zynqmp.h`
- Purpose/integration: shared interface for the ZynqMP clock drivers. It defines the common flag bits, per-type flag bits, `enum topology_type`, `struct clock_topology`, and the registration prototypes each topology node implements.
- Key points/risks/study notes: this header is the contract between firmware-derived topology data in `clkc.c` and node builders in `pll.c`, `divider.c`, `clk-gate-zynqmp.c`, and `clk-mux-zynqmp.c`. Dependencies are the generic clock framework and `linux/firmware/xlnx-zynqmp.h`.
