## `sources/bpf-next/drivers/interconnect/qcom/sdm845.c`
- Purpose: static topology description for the SDM845 Qualcomm NoC fabric under the RPMh interconnect framework. It models masters/slaves, cross-fabric links, BCM vote groups, and binds them to DT compatibles like `qcom,sdm845-*-noc`.
- Important symbols: many `struct qcom_icc_node` instances encode endpoint name, channel count, bus width, and `link_nodes`; `struct qcom_icc_bcm` groups nodes into RPMh bandwidth clock manager votes; `struct qcom_icc_desc` packages each fabric slice such as `sdm845_aggre1_noc`, `sdm845_mem_noc`, `sdm845_system_noc`.
- Dependencies/configuration: uses `dt-bindings/interconnect/qcom,sdm845.h` for node indices, `bcm-voter.h` for BCM metadata, and `icc-rpmh.h` for `qcom_icc_rpmh_probe/remove`. `qnoc_of_match` is the ABI surface to device tree.
- Integration role: this file is almost entirely declarative data consumed by the common RPMh probe. The probe selects one `qcom_icc_desc` per matched compatible and registers the graph with the generic Linux interconnect framework.
- Risks: correctness is highly table-driven. Any mismatch between DT binding indices, array entries, `num_links`, or BCM membership silently breaks path construction or vote propagation. Large fanout nodes like `qhm_tic`, `qnm_snoc`, and `xm_qdss_dap` are especially error-prone.
- Study notes: SDM845 is a representative “full-size” RPMh topology with multiple fabrics (`aggre*`, `config`, `dc`, `gladiator`, `mem`, `mmss`, `system`). It is useful as a baseline for later SoCs that reuse the same node/BCM pattern with smaller or renamed fabrics.

## `sources/bpf-next/drivers/interconnect/qcom/sdx55.c`
- Purpose: RPMh-backed interconnect description for the SDX55 modem-class SoC. It is smaller than phone-class SoCs and exposes only `mc-virt`, `mem-noc`, and `system-noc`.
- Important symbols: nodes such as `acm_tcu`, `qnm_aggre_noc`, `qnm_memnoc`, `qnm_memnoc_pcie`, and the long-fanout SNOC masters (`qhm_qdss_bam`, `qnm_aggre_noc`, `qnm_ipa`, `xm_qdss_etr`) define the reachable control/data paths. BCMs like `bcm_pn*`, `bcm_sn*`, `bcm_sh*` supply vote groupings.
- Dependencies/configuration: relies on `dt-bindings/interconnect/qcom,sdx55.h`, `bcm-voter.h`, and `icc-rpmh.h`. `qnoc_of_match` is limited to three compatible strings, so DT partitioning is correspondingly simple.
- Integration role: a pure data provider to `qcom_icc_rpmh_probe`; each `qcom_icc_desc` names the nodes and BCMs for one logical NoC block.
- Risks: the file is manually duplicated from the common Qualcomm pattern, so link fanout and BCM membership are the main fragility. `bcm_sn7` lists `xm_emac` twice, which is a visible maintenance hazard and may be intentional or a typo, but the file provides no explanation.
- Study notes: SDX55 shows a modem-oriented topology with PCIe and IPA paths split out but without the richer multimedia/display fabrics seen on handset SoCs. It is a good compact example of the RPMh descriptor style.

## `sources/bpf-next/drivers/interconnect/qcom/sdx65.c`
- Purpose: SDX65 RPMh interconnect topology; structurally close to `sdx55.c` but with updated widths, node sets, and BCM group definitions.
- Important symbols: `llcc_mc`, `acm_tcu`, `qnm_snoc_gc`, `qnm_aggre_noc`, `qnm_memnoc`, `qnm_memnoc_pcie`, and the system-facing masters/slaves in `sdx65_system_noc`. `bcm_pn0` is notable because it groups a large set of config/service nodes with `keepalive = true`.
- Dependencies/configuration: same RPMh stack as SDX55, but `dt-bindings/interconnect/qcom,sdx65.h` defines a different ABI index set. Matching uses `qcom,sdx65-mc-virt`, `-mem-noc`, and `-system-noc`.
- Integration role: feeds the common RPMh probe with three NoC descriptors; the common code handles registration, path lookup, and vote programming.
- Risks: another large declarative graph with no local validation. Differences from SDX55 are subtle enough that copy/paste drift is a real concern, especially around bus widths, channel counts, and BCM keepalive behavior.
- Study notes: compared with SDX55, this file removes some peripheral/config nodes and rebalances SNOC/PN BCMs. It is useful for spotting how Qualcomm variants evolve without changing the overall driver architecture.

## `sources/bpf-next/drivers/interconnect/qcom/sdx75.c`
- Purpose: SDX75 RPMh interconnect description for a newer modem platform. It introduces more explicit fabric partitioning, including `clk-virt`, `dc-noc`, `gem-noc`, `mc-virt`, `pcie-anoc`, and `system-noc`.
- Important symbols: `qup0_core_master/slave` and `sdx75_clk_virt` expose a dedicated clock virtual interconnect; `qnm_gemnoc_cnoc`, `qnm_gemnoc_pcie`, `qns_pcie_gemnoc`, and `qnm_system_noc_pcie_cfg` show a more explicit CNOC/GEMNOC/PCIe split; BCMs `bcm_cn0`, `bcm_sh1`, `bcm_sn1`, `bcm_sn2`, `bcm_sn4` drive bandwidth voting.
- Dependencies/configuration: includes both `icc-common.h` and `icc-rpmh.h`, plus `dt-bindings/interconnect/qcom,sdx75.h`. Registration uses manual `core_initcall()`/`module_exit()` instead of `module_platform_driver()`.
- Integration role: same common RPMh probe model, but the SoC is partitioned into more granular DT-visible blocks and a dedicated QUP clock virtual block.
- Risks: wide fanout nodes like `qhm_pcie_rscc` and `qnm_gemnoc_cnoc` are easy to desynchronize from DT binding indices. Manual init/exit is slightly different from neighboring files, so future refactors must preserve probe timing semantics.
- Study notes: this file is useful for understanding newer Qualcomm naming conventions: `gemnoc` appears central, PCIe has both config and data subgraphs, and some service/config endpoints are routed through distinct “system_noc” vs “pcie_anoc” descriptors.

## `sources/bpf-next/drivers/interconnect/qcom/sm6115.c`
- Purpose: interconnect driver for SM6115 using the older RPM-backed `icc-rpm` infrastructure, not RPMh. It describes BIMC, CNOC, SNOC, multimedia virtual paths, and a QUP clock virtual path.
- Important symbols: the local enum defines all master/slave IDs used in node tables; `struct qcom_icc_node` entries include RPM IDs (`mas_rpm_id`, `slv_rpm_id`), QoS programming (`qos_port`, `qos_mode`, priority fields), and numeric `links` arrays; `sm6115_bimc`, `sm6115_config_noc`, `sm6115_sys_noc`, `sm6115_clk_virt`, `sm6115_mmnrt_virt`, `sm6115_mmrt_virt` are the key descriptors.
- Dependencies/configuration: uses `icc-rpm.h` rather than `icc-rpmh.h`; depends on `linux/regmap.h` and per-fabric `regmap_config` blocks, interface clock lists (`snoc_intf_clocks`, `cnoc_intf_clocks`), and `bus_clk_desc` references like `bimc_clk`, `bus_1_clk`, `bus_2_clk`.
- Integration role: `qnoc_probe/qnoc_remove` from the RPM stack consume the descriptors, configure QoS registers via regmap, manage interface clocks, and translate interconnect requests into RPM votes.
- Risks: this file has more moving parts than the RPMh data-only variants: register offsets, QoS modes, clock dependencies, `ab_coeff`, and RPM IDs must all match hardware. A bad enum value or link list corrupts the topology; a bad regmap/QoS setting changes runtime behavior, not just discoverability.
- Study notes: this is the strongest contrast in the set. Study it when you need the older Qualcomm interconnect model with explicit RPM IDs and on-SoC QoS register programming, rather than the newer BCM/RPMh vote aggregation model.

## `sources/bpf-next/drivers/interconnect/qcom/sm6350.c`
- Purpose: RPMh interconnect topology for SM6350, covering aggregate NoCs, compute, config, DC, GEM, MMSS, NPU, system, and a clock virtual fabric.
- Important symbols: many nodes carry `struct qcom_icc_qosbox` attachments, which add per-port offsets, priority, and urgent-forward settings; `regmap_config` blocks such as `sm6350_aggre1_noc_regmap_config` and `sm6350_system_noc_regmap_config` indicate these fabrics require local register access; descriptors set `qos_requires_clocks = true` where QoS programming depends on active clocks.
- Dependencies/configuration: uses `dt-bindings/interconnect/qcom,sm6350.h`, `bcm-voter.h`, and `icc-rpmh.h`. Compared with purely data-driven RPMh files, this one mixes BCM voting with QoS register programming metadata.
- Integration role: common RPMh code gets both topology and fabric-local programming information. DT can instantiate separate providers for `aggre1`, `aggre2`, `compute`, `npu`, `mmss`, and similar blocks.
- Risks: this is a denser variant of the RPMh model. Besides link-table mismatches, QoSbox offsets and priorities can be wrong independently of graph correctness. Duplicate use of `bcm_cn1` across both aggregate fabrics also means cross-fabric updates require care.
- Study notes: SM6350 is a bridge between older regmap/QoS-heavy drivers and simpler RPMh table-only drivers. If you need to understand how RPMh interconnect drivers still program local QoS registers, this is a useful example.

## `sources/bpf-next/drivers/interconnect/qcom/sm7150.c`
- Purpose: RPMh interconnect description for SM7150 with fabrics for aggregate NoCs, config, DC, GEM, MMSS, compute, system, and a camera-uncompressed virtual fabric.
- Important symbols: `qnm_snoc` and `xm_qdss_dap` are large CNOC fanout masters; `qnm_cmpnoc` and `qns_cdsp_gemnoc` represent compute/CDSP integration; multimedia traffic is split between `qns_mem_noc_hf` and `qns2_mem_noc`; `sm7150_camnoc_virt` exposes uncompressed camera paths separately.
- Dependencies/configuration: built on `dt-bindings/interconnect/qcom,sm7150-rpmh.h`, `bcm-voter.h`, and `icc-rpmh.h`. No per-fabric regmap/QoS metadata is present here, so the file stays closer to the pure descriptor pattern.
- Integration role: DT selects one descriptor per fabric via `qnoc_of_match`; `qcom_icc_rpmh_probe` registers the graph and BCM voting relationships.
- Risks: large static lists invite copy/paste drift, especially the nearly identical `qnm_snoc` and `xm_qdss_dap` link sets. The split between `qns_mem_noc_hf` and `qns2_mem_noc` is important for bandwidth classing and easy to wire incorrectly.
- Study notes: compared with SM6350, this file removes explicit QoSbox/regmap metadata and leans on simpler RPMh descriptors. It is a good example of a mid-generation phone SoC using compute and camera virtual fabrics without the additional NPU subfabric complexity seen elsewhere.

## `sources/bpf-next/drivers/interconnect/qcom/sm8150.c`
- Purpose: RPMh interconnect topology for SM8150, a high-end handset SoC with aggregate, config, DC, GEM, MMSS, compute, camera virtual, memory virtual, and system fabrics.
- Important symbols: `acm_apps`, `acm_gpu_tcu`, `acm_sys_tcu`, `qnm_cmpnoc`, `qnm_gpu`, and `qxm_ecc` make GEM NoC richer than smaller SoCs; `qns_ecc` exposes a dedicated ECC sink; `qnm_aggre2_noc` fans out to both PCIe endpoints and system services; BCMs cover many domains (`ACV`, `MC0`, `MM*`, `SH*`, `SN*`, `CO*`, `CE0`, `CN0`, `QUP0`).
- Dependencies/configuration: depends on `dt-bindings/interconnect/qcom,sm8150.h`, `bcm-voter.h`, and `icc-rpmh.h`. Registration is standard `module_platform_driver`.
- Integration role: this is a large static hardware map consumed by the common RPMh interconnect provider. Its descriptors are the DT contract for all NoC segments on SM8150.
- Risks: heavy duplication with related SoCs means maintenance bugs are most likely in long `nodes[]` arrays and BCM memberships. `qhm_cnoc_dc_noc` links to `qhs_memnoc` and `qhs_llcc`, so mistakes in the DC fabric can affect low-level config reachability.
- Study notes: SM8150 is a good “flagship” reference: richer aggregate fabrics than SM7150, dedicated ECC participation in GEM NoC, dual PCIe sinks in system NoC, and a clear separation between uncompressed camera virtual paths and normal MMSS traffic.
