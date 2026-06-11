# Research: sources/bpf-next/drivers/clk/zynqmp/clk-mux-zynqmp.c

Source group: `group-001196-e48083d682e5`
Grouped report: `Docs/researches/groups/group-001196-e48083d682e5_research.md`

## `sources/bpf-next/drivers/clk/zynqmp/clk-mux-zynqmp.c`
- Purpose/integration: firmware-backed mux clock with `get_parent`/`set_parent` routed through PM APIs; used as one topology node in the dynamically built clock graph.
- Key points/risks/study notes: `zynqmp_clk_map_mux_ccf_flags()` translates ZynqMP type flags, but the result is only stored in `mux->flags` and never applied to `init.flags`; read-only selection also checks `nodes->type_flag & CLK_MUX_READ_ONLY`, mixing local and CCF flag namespaces. `get_parent()` returns `num_parents` on error as an intentional invalid index sentinel.
