# Research: sources/bpf-next/drivers/pinctrl/freescale/pinctrl-mxs.c

Source group: `group-002999-144a89c5fab2`
Grouped report: `Docs/researches/groups/group-002999-144a89c5fab2_research.md`

## `sources/bpf-next/drivers/pinctrl/freescale/pinctrl-mxs.c`
- Purpose: Core MXS/Freescale pinctrl implementation covering DT parsing, mux programming, group config programming, and pinctrl/pinmux/pinconf registration.
- Important symbols/config: `mxs_pinctrl_data` holds MMIO base and parsed SoC data; `mxs_dt_node_to_map()` translates DT nodes into mux/config maps using `fsl,drive-strength`, `fsl,voltage`, `fsl,pull-up`, and optional `reg`; `mxs_pinctrl_set_mux()` writes mux bits per pin; `mxs_pinconf_group_set()` programs drive/voltage/pull registers and caches `g->config`.
- Dependencies/integration: depends on `pinctrl-mxs.h` macros/layout, Linux pinctrl core ops, DT child-node layout, and MMIO offsets supplied in `soc->regs`; probe flow is `of_iomap()` -> `mxs_pinctrl_probe_dt()` -> `pinctrl_register()`.
- Risks: DT parsing assumes function nodes with the same name are contiguous; the code warns about this but still only the first cluster is reliable. `mxs_pinctrl_desc` is a writable global mutated per probe, which is acceptable in typical single-instance use but is shared state.
- Study notes: pure config-only nodes are recognized by missing `reg`; group names are synthesized as `"<node>.<reg>"` for muxed nodes, which matters for DT map matching and free-path ownership.
