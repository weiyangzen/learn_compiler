## `sources/bpf-next/drivers/interconnect/qcom/icc-rpmh.c`
Shared RPMh-backed Qualcomm interconnect implementation. It wires Linux ICC provider callbacks to Qualcomm BCM voting and optional QoS register programming.

Important symbols: `qcom_icc_set_qos()` writes `QOSGEN_MAINCTL_LO()` fields via `regmap_update_bits()` using `QOS_DISABLE_MASK`, `QOS_DFLT_PRIO_MASK`, and `QOS_SLV_URG_MSG_EN_MASK`; `qcom_icc_pre_aggregate()` clears per-bucket `sum_avg`/`max_peak` and stages node BCMs in the voter; `qcom_icc_aggregate()` sums average bandwidth, tracks peak bandwidth, and applies `node->init_avg/init_peak` as per-bucket floors; `qcom_icc_set()` commits votes with `qcom_icc_bcm_voter_commit()`; `qcom_icc_bcm_init()` pulls BCM address/aux data from command DB and back-links nodes to BCMs; `qcom_icc_rpmh_probe()` builds the provider from a `qcom_icc_desc`, optionally maps QoS registers and clocks, registers the provider, and populates child NoC devices.

Dependencies and integration: depends on Linux ICC core, `regmap`, bulk clocks, device tree match data, Qualcomm command DB, and the BCM voter helper layer from `bcm-voter.h`. All RPMh SoC files in this subset feed static `qcom_icc_desc` data into this probe path.

Risks: `qcom_icc_rpmh_probe()` calls `qcom_icc_bcm_init()` in a loop without checking its return value, so command-DB failures can be logged but not stop probe from continuing. QoS setup is explicitly best-effort: missing regmap/clocks or programming failures only skip QoS, not provider registration. `qcom_icc_bcm_init()` appends BCM pointers into fixed-size `qn->bcms[]` with no visible bounds check.

Study notes: this is the core file to read first for RPMh platforms; the SoC files are mostly declarative data consumed here.

## `sources/bpf-next/drivers/interconnect/qcom/icc-rpmh.h`
Header defining the RPMh-side data model shared by `icc-rpmh.c` and per-SoC topology files.

Important symbols/configuration: `struct qcom_icc_provider` wraps `struct icc_provider` plus BCM list, node list, voter, QoS `regmap`, and bulk clocks; `struct bcm_db` mirrors command-DB auxiliary data layout; `struct qcom_icc_qosbox` stores per-node QoS programming info with up to `MAX_PORTS` offsets; `struct qcom_icc_node` stores topology metadata, runtime aggregate buckets, BCM backreferences, and a flexible `link_nodes[]` array; `struct qcom_icc_bcm` stores RPMh vote state, scaling, enable masks, keepalive, aux data, and a flexible node list; `struct qcom_icc_desc` is the SoC-facing descriptor consumed by probe, including optional `regmap_config` and `qos_requires_clocks`.

Dependencies and integration: pulls in `dt-bindings/interconnect/qcom,icc.h` for bucket/tag definitions and `linux/regmap.h`. This header is the ABI-like contract between static SoC description tables and the shared RPMh provider.

Risks: several limits are compile-time constants (`MAX_BCM_PER_NODE`, `MAX_PORTS`, etc.) but no bounds enforcement is visible in this header. The flexible-array structs make initialization order and static storage correctness important.

Study notes: when reading SoC files, map every node/BCM/descriptor field back to these structs; most “logic” in those files is data population.

## `sources/bpf-next/drivers/interconnect/qcom/kaanapali.c`
SoC-specific RPMh NoC description for Qualcomm Kaanapali. The file is almost entirely static topology, QoS, BCM, and device-tree match data.

Important symbols/configuration: hundreds of `static struct qcom_icc_node` entries define endpoints, transit nodes, and links; QoS-programmable masters embed inline `const struct qcom_icc_qosbox` objects with port offsets and priority settings; `bcm_*` objects group nodes into RPMh Bus Clock Managers with `enable_mask`, `keepalive`, or custom `vote_scale`; per-fabric `qcom_icc_desc` objects such as `kaanapali_aggre_noc`, `kaanapali_gem_noc`, `kaanapali_mmss_noc`, and `kaanapali_system_noc` provide node arrays, BCM arrays, optional `regmap_config`, and `qos_requires_clocks` for fabrics that need clocks during QoS programming.

Dependencies and integration: depends on `icc-rpmh.h`, `bcm-voter.h`, Linux ICC APIs, and the DT binding header `qcom,kaanapali-rpmh.h`. The platform driver delegates all runtime behavior to `qcom_icc_rpmh_probe()`/`qcom_icc_rpmh_remove()`.

Risks: correctness is table-driven and fragile; link arrays, node indices, BCM membership, QoS port offsets, and `max_register` bounds must all stay consistent by hand. QoS-bearing fabrics that set `qos_requires_clocks` rely on clock discovery working at probe time.

Study notes: useful as a reference for the RPMh descriptor style. Compare its inline QoS literals and broad multi-fabric coverage against `milos.c`, which uses named `qosbox` objects more heavily.

## `sources/bpf-next/drivers/interconnect/qcom/milos.c`
RPMh NoC description for Qualcomm Milos. Like `kaanapali.c`, this is declarative topology data, but it uses named `qcom_icc_qosbox` variables and forward declarations to manage a large graph.

Important symbols/configuration: separate `*_qos` objects define register offsets and priorities, then get attached to `qcom_icc_node` definitions; nodes are grouped into fabrics such as `milos_aggre1_noc`, `milos_aggre2_noc`, `milos_cnoc_cfg`, `milos_gem_noc`, `milos_mmss_noc`, `milos_pcie_anoc`, and `milos_system_noc`; BCM groups (`bcm_cn0`, `bcm_sh1`, `bcm_sn*`, etc.) define RPMh voting domains, keepalive behavior, and enable masks. Some descriptors, such as `milos_aggre1_noc` and `milos_lpass_ag_noc`, provide nodes and QoS mapping without any BCM list.

Dependencies and integration: depends on `icc-common.h`, `icc-rpmh.h`, `bcm-voter.h`, and `qcom,milos-rpmh.h`. Runtime ownership again sits in the shared RPMh probe/remove path.

Risks: the forward-declaration-heavy structure makes it easy to introduce topology/link mistakes during edits. BCM coverage is selective, so some fabrics appear purely topological from this file’s perspective. QoS data is still manually synchronized with regmap ranges and fabric layout.

Study notes: Milos is a good contrast with Kaanapali because it shows the same provider model with a different fabric split, extra CNOC configuration targets, and dual PCIe masters.

## `sources/bpf-next/drivers/interconnect/qcom/msm8909.c`
Legacy Qualcomm RPM-backed NoC description for MSM8909. Unlike the RPMh files, this feeds the older `icc-rpm` provider with RPM master/slave IDs and NOC/BIMC QoS metadata.

Important symbols/configuration: the local enum defines node IDs used in arrays and link lists; each `qcom_icc_node` carries `id`, `buswidth`, `mas_rpm_id`, `slv_rpm_id`, QoS mode/priority/port fields, and link IDs; descriptors `msm8909_bimc`, `msm8909_pcnoc`, and `msm8909_snoc` set `type`, `bus_clk_desc`, `regmap_cfg`, `qos_offset`, and in some cases `ab_coeff`.

Dependencies and integration: depends on `icc-rpm.h`, DT binding `qcom,msm8909.h`, Linux ICC core, and shared `qnoc_probe()`/`qnoc_remove()` for runtime behavior. `bimc_clk`, `bus_0_clk`, and `bus_1_clk` are referenced through the shared RPM layer.

Risks: this file is heavily index- and ID-driven; mistakes in enum values, array placement, or RPM IDs silently miswire the fabric. QoS mode selection varies per node and must align with hardware expectations. Several multimedia paths also depend on `ab_coeff` tuning.

Study notes: read this as the RPM-era counterpart to the RPMh tables: same conceptual graph, but with explicit RPM addressing instead of BCM objects.

## `sources/bpf-next/drivers/interconnect/qcom/msm8916.c`
RPM-backed NoC description for MSM8916, split across `snoc`, `bimc`, and `pcnoc`.

Important symbols/configuration: the enum provides node IDs; `qcom_icc_node` entries describe masters, slaves, and intermediate nodes with link-ID arrays and optional QoS settings; descriptors `msm8916_snoc`, `msm8916_bimc`, and `msm8916_pcnoc` configure `QCOM_ICC_NOC` vs `QCOM_ICC_BIMC`, clock descriptors, regmap ranges, and QoS offsets.

Dependencies and integration: built on `icc-rpm.h` and the binding header `qcom,msm8916.h`; the platform driver uses `qnoc_probe()`/`qnoc_remove()` rather than the RPMh path.

Risks: many nodes use `-1` RPM IDs, so behavior depends on how the shared RPM layer treats non-addressable or AP-owned nodes. The topology has multiple bridge nodes (`pcnoc_snoc_*`, `bimc_snoc_*`, `mm_int_*`) that are easy to misindex.

Study notes: compared with MSM8909, this file keeps the same general modeling style but changes node inventory, graph shape, and which nodes have concrete RPM IDs.

## `sources/bpf-next/drivers/interconnect/qcom/msm8937.c`
RPM-backed NoC description for MSM8937 with four fabrics: `bimc`, `pcnoc`, `snoc`, and `snoc-mm`.

Important symbols/configuration: adds more intermediate PNOC nodes (`pcnoc_int_0..3`), extra multimedia/bus masters (`MASTER_XM_USB_HS1`, `MASTER_VFE1`, `MASTER_CPP`), and a separate `msm8937_snoc_mm` descriptor for camera/display/video traffic; `msm8937_pcnoc` sets `keep_alive = true`; `msm8937_bimc` and `msm8937_snoc_mm` use `ab_coeff = 154`.

Dependencies and integration: depends on `icc-rpm.h`, the binding header `qcom,msm8937.h`, and the shared RPM probe/remove functions.

Risks: this is one of the denser RPM files in the subset; the additional PNOC intermediate nodes and split SNOC/SNOC-MM fabric increase the chance of link or placement errors. Many nodes carry concrete RPM IDs, so table mistakes can affect real vote routing rather than only local topology.

Study notes: useful for seeing how the older RPM model scales to more complex multimedia and USB/crypto routing without adopting RPMh BCM descriptors.

## `sources/bpf-next/drivers/interconnect/qcom/msm8939.c`
RPM-backed NoC description for MSM8939, again using `snoc`, `snoc-mm`, `bimc`, and `pcnoc` descriptors.

Important symbols/configuration: topology adds dual MDP masters (`mas_mdp0`, `mas_mdp1`), dual USB HS slaves/masters, and three SNOC-to-BIMC multimedia paths (`snoc_bimc_0/1/2_*`); `msm8939_snoc_mm` groups display/video/camera traffic around `mm_int_*`; regmap configs follow the same pattern as other RPM drivers.

Dependencies and integration: depends on `icc-rpm.h`, `qcom,msm8939.h`, and the shared `qnoc_probe()` path.

Risks: many node entries leave RPM IDs unset (`-1`), so correctness leans heavily on topology and QoS metadata. The multimedia fabric is manually split across several intermediate nodes, which is easy to mis-maintain.

Study notes: structurally close to MSM8916 but expanded for more display and USB paths; a good comparison point for how Qualcomm reused the older RPM data model across related SoCs.

## `sources/bpf-next/drivers/interconnect/qcom/msm8953.c`
RPM-backed NoC description for MSM8953. This file mixes AP-owned QoS metadata with a smaller set of explicit RPM IDs and adds interface-clock requirements.

Important symbols/configuration: descriptors `msm8953_bimc`, `msm8953_pcnoc`, `msm8953_snoc`, and `msm8953_snoc_mm` define the four fabrics; `msm8953_pcnoc_intf_clocks[] = { "pcnoc_usb3_axi" }` is unique in this subset and feeds `num_intf_clocks`; many nodes model IPA, USB3, WCSS, and multimedia paths; `ab_coeff = 153` is used on `bimc` and `snoc_mm`.

Dependencies and integration: depends on `icc-rpm.h`, DT binding `qcom,msm8953.h`, Linux clocks, and the shared RPM provider.

Risks: interface-clock dependence makes the PCNOC descriptor more sensitive to missing clock bindings. Many nodes mark QoS as invalid by pairing `NOC_QOS_MODE_INVALID` with `qos_port = -1`; that depends on the shared code correctly ignoring the port field in invalid mode. As with the other RPM files, graph correctness is entirely table-driven.

Study notes: this file is a good example of the “late RPM, pre-RPMh” style: richer peripheral modeling and clock/interface details, but still driven through `qnoc_probe()` rather than BCM voters.
