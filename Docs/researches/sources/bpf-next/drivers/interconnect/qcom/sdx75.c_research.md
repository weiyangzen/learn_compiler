# Research: sources/bpf-next/drivers/interconnect/qcom/sdx75.c

Source group: `group-002043-c7d95e827c23`
Grouped report: `Docs/researches/groups/group-002043-c7d95e827c23_research.md`

## `sources/bpf-next/drivers/interconnect/qcom/sdx75.c`
- Purpose: SDX75 RPMh interconnect description for a newer modem platform. It introduces more explicit fabric partitioning, including `clk-virt`, `dc-noc`, `gem-noc`, `mc-virt`, `pcie-anoc`, and `system-noc`.
- Important symbols: `qup0_core_master/slave` and `sdx75_clk_virt` expose a dedicated clock virtual interconnect; `qnm_gemnoc_cnoc`, `qnm_gemnoc_pcie`, `qns_pcie_gemnoc`, and `qnm_system_noc_pcie_cfg` show a more explicit CNOC/GEMNOC/PCIe split; BCMs `bcm_cn0`, `bcm_sh1`, `bcm_sn1`, `bcm_sn2`, `bcm_sn4` drive bandwidth voting.
- Dependencies/configuration: includes both `icc-common.h` and `icc-rpmh.h`, plus `dt-bindings/interconnect/qcom,sdx75.h`. Registration uses manual `core_initcall()`/`module_exit()` instead of `module_platform_driver()`.
- Integration role: same common RPMh probe model, but the SoC is partitioned into more granular DT-visible blocks and a dedicated QUP clock virtual block.
- Risks: wide fanout nodes like `qhm_pcie_rscc` and `qnm_gemnoc_cnoc` are easy to desynchronize from DT binding indices. Manual init/exit is slightly different from neighboring files, so future refactors must preserve probe timing semantics.
- Study notes: this file is useful for understanding newer Qualcomm naming conventions: `gemnoc` appears central, PCIe has both config and data subgraphs, and some service/config endpoints are routed through distinct “system_noc” vs “pcie_anoc” descriptors.
