## `sources/bpf-next/drivers/interconnect/qcom/msm8974.c`
- Purpose: RPM-backed Qualcomm NoC description for MSM8974, modeling BIMC/CNOC/MNOC/OCMEM(PONOC)/PNOC/SNOC as static `qcom_icc_node` graphs consumed by the common `qnoc_probe`/`qnoc_remove` path from `icc-rpm.h`.
- Important symbols: the top-level anonymous `enum` defines per-file node IDs; each fabric has a `*nodes[]` table and a `qcom_icc_desc` (`msm8974_bimc`, `msm8974_cnoc`, `msm8974_mnoc`, `msm8974_onoc`, `msm8974_pnoc`, `msm8974_snoc`). `msm8974_get_bw()` is a stub that always returns zero average and peak bandwidth.
- Configuration details: most nodes only carry `name`, `id`, `buswidth`, RPM master/slave IDs, and optional static `links`; only some fabrics specify `bus_clk_desc` (`bimc_clk`, `bus_0/1/2_clk`, `gpu_mem_2_clk`). `ignore_enxio = true` is set on all descriptors; `keep_alive = true` appears only on PNOC.
- Dependencies/integration: depends on DT-visible IDs from `dt-bindings/interconnect/qcom,msm8974.h`, Linux interconnect core types, and clock descriptors exported by the Qualcomm RPM interconnect layer. Binding selection is by `compatible` in `msm8974_noc_of_match`.
- Risks: because `get_bw()` is a no-op, any SoC-specific bandwidth readback/translation is intentionally absent here; correctness depends entirely on static node metadata and the shared RPM backend. This file is also very table-heavy, so bad RPM IDs or link targets would be hard to detect locally.
- Study notes: this is the simplest pattern in the set: mostly declarative node/link data, minimal register/QoS programming, and no per-fabric `regmap_config`.

## `sources/bpf-next/drivers/interconnect/qcom/msm8976.c`
- Purpose: MSM8976 interconnect topology and QoS/register metadata for four fabrics (`bimc`, `pcnoc`, `snoc`, `snoc-mm`) using the shared Qualcomm NoC driver.
- Important symbols: node structs add richer fields than MSM8974, notably `.channels`, `.ib_coeff`, and nested `.qos` settings (`ap_owned`, `qos_mode`, priorities, `qos_port`). Each fabric has a `regmap_config`; `msm8976_bimc` sets `type = QCOM_ICC_BIMC`, while the others use `QCOM_ICC_NOC`.
- Configuration details: `qos_offset` is `0x8000` for BIMC and `0x7000` for the NOC fabrics; `ab_coeff = 154` is present on BIMC and `snoc-mm`. `msm8976_bimc_regmap_config.max_register = 0x62000`, `pcnoc = 0x14000`, `snoc = 0x1A000`. `pcnoc` also sets `keep_alive = true`.
- Dependencies/integration: ties DT `compatible` strings to descriptors through `msm8976_noc_of_match`; uses `icc-rpm.h` common probe/remove and Qualcomm clock descriptors like `bimc_clk`, `bus_0_clk`, `bus_1_clk`, `bus_2_clk`.
- Risks: several nodes intentionally have `mas_rpm_id`/`slv_rpm_id = -1`, so not every path is RPM-addressable; behavior relies on the common code tolerating software-only/QoS-only nodes. `snoc-mm` reuses `msm8976_snoc_regmap_config`, so register layout compatibility between those blocks is assumed by data.
- Study notes: compared with MSM8974, this file shows the transition from pure topology tables to topology plus per-port QoS programming.

## `sources/bpf-next/drivers/interconnect/qcom/msm8996.c`
- Purpose: full MSM8996 NoC/QoS description across eight fabrics (`a0noc`, `a1noc`, `a2noc`, `bimc`, `cnoc`, `mnoc`, `pnoc`, `snoc`) with separate aggregate/interface clock requirements and regmap-backed QoS programming.
- Important symbols: small clock name arrays (`mm_intf_clocks`, `a0noc_intf_clocks`, `a2noc_intf_clocks`) feed descriptor `intf_clocks`; node structs make heavy use of `.qos`, `.ib_coeff`, and multi-link fanout; each fabric has its own `regmap_config` and `qcom_icc_desc`.
- Configuration details: descriptor types split between `QCOM_ICC_NOC` and `QCOM_ICC_BIMC`; `ab_coeff = 154` is set on BIMC and MNOC; `bus_clk_desc` varies by fabric (`aggre1_branch_clk`, `aggre2_branch_clk`, `mmaxi_0_clk`, `bus_0/1/2_clk`, `bimc_clk`). Regmap windows range from CNOC’s `0x1000` to SNOC’s `0x20000`.
- Dependencies/integration: depends on both external DT IDs (`dt-bindings/interconnect/qcom,msm8996.h`) and the local internal ID header `msm8996.h`; registered through `qnoc_probe`/`qnoc_remove` with a manual `core_initcall`/`module_exit` pair instead of `module_platform_driver`.
- Risks: two ID namespaces are in play, so array indexing correctness depends on the local header matching the node table layout used by this C file. Some nodes use `qos_port = -1` or `ap_owned = false`, meaning QoS ownership and programmability vary by path and need to be interpreted by shared code.
- Study notes: this file is a good reference for the “fully featured” RPM-era pattern: interface clocks, multiple aggregation fabrics, many config slaves, and explicit init/exit rather than the helper macro.

## `sources/bpf-next/drivers/interconnect/qcom/msm8996.h`
- Purpose: local numeric ID map for MSM8996 interconnect nodes used to index the `*_nodes[]` arrays in `msm8996.c`.
- Important symbols: `#define` constants for all masters and slaves, numbered densely from `MSM8996_MASTER_PCIE_0` through `MSM8996_SLAVE_SERVICE_SNOC`.
- Dependencies/integration: included only by the C driver, separate from the DT binding header; it provides the internal array indices that the common interconnect framework sees inside this driver.
- Risks: any mismatch between these constants and the arrays in `msm8996.c` would silently miswire topology. Because the file is purely numeric metadata, drift is easy during refactors.
- Study notes: this header is not a public binding here; it is internal scaffolding that lets the driver use readable symbolic indices without duplicating numeric literals in array initializers.

## `sources/bpf-next/drivers/interconnect/qcom/osm-l3.c`
- Purpose: active interconnect provider for Qualcomm OSM/EPSS L3 paths; unlike the table-only NoC files, this driver reads hardware LUTs and writes a performance-state register based on requested peak bandwidth.
- Important symbols: `qcom_osm_l3_icc_provider` stores MMIO base, parsed LUT frequencies, and the embedded `icc_provider`; `qcom_osm_l3_desc` captures per-compatible register layout; `qcom_osm_l3_set()` converts `dst->peak_bw` to B/s, divides by node bus width, scans `lut_tables`, and writes the selected state.
- Configuration details: supports OSM and EPSS variants via descriptor data (`lut_row_size`, `reg_freq_lut`, `reg_perf_state`). Probe requires `"xo"` and `"alternate"` clocks, checks `REG_ENABLE`, parses up to `LUT_MAX_ENTRIES`, and stops when two consecutive frequencies match.
- Dependencies/integration: uses generic interconnect provider APIs (`icc_provider_init`, `icc_node_create_dyn`, `icc_link_nodes`, `icc_provider_register`) rather than `icc-rpm.h`. Device selection is by `osm_l3_of_match`, with some compatibles sharing the same descriptor.
- Risks: the created link is hardcoded with `MASTER_OSM_L3_APPS` and `SLAVE_OSM_L3`, so EPSS compatibles rely on compatible index layout in the DT binding. `hw_rate`/`xo_rate` are `static` inside probe, so multiple instances share those cached variables. The provider only reacts to peak bandwidth, not average bandwidth.
- Study notes: this is the only file here with real runtime logic and dynamic node creation; it is useful for understanding how non-RPM Qualcomm interconnect providers plug directly into the ICC core.

## `sources/bpf-next/drivers/interconnect/qcom/qcm2290.c`
- Purpose: QCM2290 NoC description spanning BIMC, CNOC, SNOC, and three virtual fabrics (`qup_virt`, `mmnrt_virt`, `mmrt_virt`) using the Qualcomm RPM/QNOC backend.
- Important symbols: the local `enum` defines all node IDs; nodes use per-port QoS fields heavily, and some masters add per-node clock/coefficient data (`mas_appss_proc` has `bus_clk_desc`, `ab_coeff`, `ib_coeff`). Descriptors choose among `QCOM_ICC_BIMC`, `QCOM_ICC_NOC`, and `QCOM_ICC_QNOC`.
- Configuration details: BIMC has `qos_offset = 0x8000` and `ab_coeff = 153`; SNOC and both MM virtual fabrics use `qos_offset = 0x15000` with the same `qcm2290_snoc_regmap_config`; most descriptors set `keep_alive = true`.
- Dependencies/integration: depends on `dt-bindings/interconnect/qcom,qcm2290.h`, `icc-rpm.h`, common `qnoc_probe`/`qnoc_remove`, and several shared clock descriptors (`bimc_clk`, `bus_1_clk`, `bus_2_clk`, `qup_clk`, `mmaxi_0_clk`, `mmaxi_1_clk`).
- Risks: RT/NRT multimedia paths are split into separate virtual descriptors but share SNOC register layout assumptions. Many slave RPM IDs are large/noncontiguous, so correctness is entirely data-driven. Virtual fabrics mean consumers must land on the right DT-compatible block for the intended path.
- Study notes: this file shows a later hybrid style where the same common backend handles both physical NoCs and “virtual” path aggregators.

## `sources/bpf-next/drivers/interconnect/qcom/qcs404.c`
- Purpose: QCS404 interconnect graph for BIMC, PCNOC, and SNOC, using the Qualcomm RPM NoC backend with regmap-based QoS programming.
- Important symbols: node definitions resemble MSM8976-era data with QoS fields on many masters, intermediate aggregator nodes like `PCNOC_INT_*`/`PCNOC_S_*`, and three descriptors (`qcs404_bimc`, `qcs404_pcnoc`, `qcs404_snoc`).
- Configuration details: BIMC uses `QCOM_ICC_BIMC`, `qos_offset = 0x8000`, `ab_coeff = 153`; PCNOC and SNOC use `QCOM_ICC_NOC` with offsets `0x7000` and `0x11000`. `pcnoc` sets `keep_alive = true`.
- Dependencies/integration: wired through `qnoc_probe`/`qnoc_remove`, DT compatibles in `qcs404_noc_of_match`, and RPM/clock infrastructure from `icc-rpm.h`.
- Risks: many nodes have `mas_rpm_id` or `slv_rpm_id` set to `-1`, especially config/peripheral blocks, so some paths are descriptive/QoS-only. The driver does not set `.sync_state` in the platform driver, unlike several newer files here.
- Study notes: this is a compact example of a mid-generation RPM NoC driver with explicit intermediate fabric nodes and fewer per-descriptor knobs than MSM8996/QCM2290.

## `sources/bpf-next/drivers/interconnect/qcom/qcs615.c`
- Purpose: RPMh-era interconnect topology for QCS615, expressed as pointer-linked `qcom_icc_node` objects plus BCM vote groups, and served by the RPMh backend (`qcom_icc_rpmh_probe`).
- Important symbols: nodes are declared as real objects and connected with `.link_nodes = { &other_node, ... }` instead of numeric link IDs; QoS is expressed with embedded `qcom_icc_qosbox` blocks carrying port offsets, priority, and urgent-forwarding. Bandwidth domains are grouped in many `qcom_icc_bcm` structs (`bcm_cn0`, `bcm_mm*`, `bcm_sn*`, etc.).
- Configuration details: each fabric descriptor (`qcs615_aggre1_noc`, `config_noc`, `gem_noc`, `mmss_noc`, `system_noc`, and the virtual blocks) supplies a `regmap_config`, node list, and optional BCM list. `qos_requires_clocks = true` is set on `aggre1_noc`. Keepalive behavior mostly lives in BCMs, not descriptors.
- Dependencies/integration: depends on `dt-bindings/interconnect/qcom,qcs615-rpmh.h`, `bcm-voter.h`, and `icc-rpmh.h`; registration is through a manual `core_initcall`/`module_exit` driver pair with `sync_state = icc_sync_state`.
- Risks: the graph is manually wired by C pointers and forward declarations, so maintenance errors can create subtle topology bugs. Because many service/config nodes are only structural endpoints, understanding real bandwidth propagation requires reading both node links and BCM membership together.
- Study notes: this is the clearest example here of the newer RPMh model: topology, QoS programming, and BCM aggregation are all first-class data rather than mostly RPM ID tables.
