# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm8150.c

Source group: `group-003033-0c62206a8e42`
Grouped report: `Docs/researches/groups/group-003033-0c62206a8e42_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-sm8150.c`
- Purpose: SM8150 TLMM driver for a larger four-tile pin controller. It describes 175 GPIO-numbered pads plus special UFS/SDC pins and exports them through the common MSM pinctrl core.
- Important symbols/config: `sm8150_tiles[]` introduces `NORTH/SOUTH/EAST/WEST`. `PINGROUP` assigns per-pin register offsets and tile ownership. `sm8150_pdc_map[]` provides wake routing, and `sm8150_pinctrl` enables `.wakeirq_dual_edge_errata = true`.
- Dependencies: standard Linux module/platform/of APIs plus `pinctrl-msm.h`. The file relies on generic MSM helpers for probe and all runtime register programming.
- Integration role: binds to `qcom,sm8150-pinctrl`, exposes the SoC mux catalog to DT, and lets the shared MSM driver implement the actual pinctrl/gpio/irq behavior.
- Risks: some tables visibly contain duplicate entries, such as repeated names in `nav_pps_groups` and `qdss_cti_groups`, and `sm8150_pdc_map[]` maps some GPIOs to multiple wakeirq IDs (`39`, `51`, `88`, `144`), which is likely intentional hardware modeling but is easy to break if edited casually. The file also mixes many overlapping debug, DDR, and peripheral muxes on the same pins, so DTS conflicts are easy.
- Study notes: the `sm8150_functions[]` array is the externally visible function namespace; when reading a pin’s capabilities, cross-check its entry in `sm8150_groups[]` against the corresponding `*_groups[]` array to see whether the function is globally defined or actually reachable on that pad.
