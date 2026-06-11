## `sources/bpf-next/drivers/interconnect/qcom/sm8250.c`
Purpose: static topology description for the SM8250 Qualcomm NoC/RPMh interconnect provider. The file is almost entirely declarative: it defines interconnect nodes, bandwidth constraint managers (`qcom_icc_bcm`), per-fabric descriptors (`qcom_icc_desc`), and the DT match table used by the generic RPMh probe/remove helpers.

Important symbols/configuration:
- `struct qcom_icc_node` instances encode endpoint names, channel count, bus width, and graph edges via `link_nodes`.
- `struct qcom_icc_bcm` groups nodes into RPMh-voted bandwidth domains; examples: `bcm_cn0` for config fabric, `bcm_mc0`/`bcm_acv` for memory controller, `bcm_qup0` for QUP virtual clocks.
- Fabric descriptors such as `sm8250_aggre1_noc`, `sm8250_config_noc`, `sm8250_gem_noc`, `sm8250_mmss_noc`, `sm8250_system_noc` map DT-binding IDs from `qcom,sm8250.h` to node pointers.
- `qnoc_of_match` selects one descriptor per compatible string; `qcom_icc_rpmh_probe`/`qcom_icc_rpmh_remove` do the runtime registration.

Dependencies/integration:
- Depends on Qualcomm ICC core headers `bcm-voter.h` and `icc-rpmh.h`, Linux interconnect core APIs, and DT binding enums.
- This file is a SoC-specific data table consumed by the shared RPMh interconnect implementation rather than containing custom runtime logic.

Risks:
- Very high manual-maintenance risk: every `num_links` must match `link_nodes`, and every descriptor index must stay aligned with DT-binding constants.
- Large fanout nodes like `qnm_snoc` and `xm_qdss_dap` are easy places for silent topology mistakes.
- Service nodes (`srvc_*`) and empty BCM arrays rely on the generic code tolerating sparse/minimal fabrics.

Study notes:
- Naming is structural: `qhm/qnm/qxm/xm` are masters, `qhs/qns/xs/ebi` are slaves/endpoints, `srvc_*` are service nodes.
- The file shows SM8250 still has separate virtual descriptors for QUP clocks (`sm8250_qup_virt`) and MC (`sm8250_mc_virt`), which helps explain how clock-like or memory-controller paths are exposed through ICC.

## `sources/bpf-next/drivers/interconnect/qcom/sm8350.c`
Purpose: SM8350 NoC topology for the Qualcomm RPMh interconnect framework. Like SM8250, this is a declarative graph plus BCM grouping layer wired into the common `qcom_icc_rpmh_probe()` path.

Important symbols/configuration:
- Core graph objects are `qcom_icc_node` definitions for A1/A2 aggregation NoCs, config NoC, GEM NoC, LPASS AG NoC, MMSS NoC, compute/NSP NoC, system NoC, and MC virtual path.
- `qnm_gemnoc_cnoc` is the large config-fabric master with a 56-link fanout into many config slaves and internal bridge nodes.
- `qhm_config_noc` plus `qhs_lpass_*` define an explicit LPASS aggregation/config subgraph.
- `sm8350_compute_noc` is actually backed by `nsp_noc_nodes`, reflecting CDSP/NSP-specific traffic rather than the earlier SM8250 NPU-only layout.
- BCM groupings are split across CN/CO/MM/SH/SN families; notable ones are `bcm_cn0..2`, `bcm_mm0/1/4/5`, and `bcm_co0/co3`.

Dependencies/integration:
- Uses `dt-bindings/interconnect/qcom,sm8350.h` for descriptor array indices.
- Integrates through the shared RPMh transport layer in `icc-rpmh.h` and shared BCM voter support.

Risks:
- Empty BCM arrays for some fabrics (`aggre1_noc`, `dc_noc`, `lpass_ag_noc`) mean correctness depends entirely on shared code behavior.
- Descriptor contents must match the binding enums exactly; misindexed arrays would misroute client requests without obvious local compile failures.
- There are many similarly named config and bridge nodes (`qnm_*cfg`, `qns_*cfg`, `qhs_*cfg`), so directionality is easy to misread during maintenance.

Study notes:
- Compared with SM8250, this topology folds more CNOC traffic behind GEM NoC masters (`qnm_gemnoc_cnoc`, `qnm_gemnoc_pcie`) and introduces a dedicated LPASS AG fabric.
- `bcm_sn5`/`bcm_sn6` group PCIe masters directly, showing BCMs are not limited to slave-side nodes.

## `sources/bpf-next/drivers/interconnect/qcom/sm8450.c`
Purpose: SM8450 interconnect topology for the RPMh-backed Qualcomm ICC provider, including both normal and display-dedicated memory paths.

Important symbols/configuration:
- Same overall pattern: `qcom_icc_node` graph, `qcom_icc_bcm` groups, `qcom_icc_desc` per compatible, and `qnoc_of_match`.
- Adds `icc-common.h` and `linux/property.h`, suggesting closer coupling to newer shared ICC infrastructure.
- Display-specific parallel paths are explicit: `*_disp` nodes (`qnm_mnoc_hf_disp`, `llcc_mc_disp`, `ebi_disp`, etc.) and separate BCMs (`bcm_acv_disp`, `bcm_mc0_disp`, `bcm_mm0_disp`, `bcm_mm1_disp`, `bcm_sh0_disp`, `bcm_sh1_disp`).
- `sm8450_clk_virt` exposes QUP core master/slave links as a dedicated clock-like ICC fabric.
- `qns_ddrss_cfg` contains a visible `//FIXME where is link`, which is the most obvious incomplete topology marker in the provided set.

Dependencies/integration:
- Uses DT-binding IDs from `qcom,sm8450.h`.
- Shared runtime behavior still comes from `qcom_icc_rpmh_probe/remove`; this file only registers data.
- Unlike older files, driver registration uses `core_initcall()` plus explicit `module_exit()` instead of `module_platform_driver()`.

Risks:
- The `qns_ddrss_cfg` FIXME indicates an acknowledged missing or uncertain edge in the graph.
- Dual normal/display paths increase the chance of inconsistent bandwidth modeling between mirrored nodes and BCMs.
- Some nodes route to config/service nodes without reciprocal visibility in the same local section, so auditing requires careful graph tracing.

Study notes:
- This file is a good transition point between older “plain topology table” drivers and newer, more specialized SoC layouts: virtual clock fabric, LPASS AG fabric, dedicated display memory-controller path, and split PCIe ANOC fabric all appear here.
- The change to `core_initcall()` is ABI/initialization-relevant: probe registration timing differs from the macro-generated module init path.

## `sources/bpf-next/drivers/interconnect/qcom/sm8550.c`
Purpose: SM8550 RPMh interconnect topology, continuing the newer split-fabric style with `config_noc`, `cnoc_main`, LPASS subfabrics, PCIe ANOC, MMSS, GEM, system, and NSP/CDSP-specific descriptors.

Important symbols/configuration:
- Includes `icc-common.h`, but unlike SM8650 there is no local `regmap_config` or QoS programming data in this file.
- `qsm_cfg` is the main config master; `qnm_gemnoc_cnoc` handles CNOC-main style traffic; `qnm_gemnoc_pcie` bridges to PCIe slaves.
- LPASS is split across `sm8550_lpass_ag_noc`, `sm8550_lpass_lpiaon_noc`, and `sm8550_lpass_lpicx_noc`.
- `sm8550_cnoc_main` is a separate descriptor from `sm8550_config_noc`, reflecting a two-stage control/config topology.
- BCM structure is more segmented: `bcm_cn0` for most config/main CNOC nodes, `bcm_cn1` for display-only config, `bcm_lp0` for LPASS low-power path, `bcm_ubw0` does not exist yet here.

Dependencies/integration:
- Uses `dt-bindings/interconnect/qcom,sm8550-rpmh.h`, so binding IDs are SoC- and transport-specific.
- Shared probe/remove again come from `icc-rpmh.h`; the file only supplies descriptors and device matches.
- Uses `core_initcall()` registration like SM8450.

Risks:
- Several descriptors omit explicit service nodes compared with earlier SoCs, so it is easier to accidentally miss terminal or maintenance-only paths.
- BCM packing is dense; `bcm_cn0` mixes config nodes and bridge masters/slaves, making later review of vote scope harder.
- Because there is no local QoS metadata, any QoS behavior must come from shared defaults or hardware defaults; that matters when comparing with SM8650.

Study notes:
- This is a cleaner evolutionary step from SM8450: `config_noc` and `cnoc_main` are now distinct first-class descriptors, and LPASS low-power routing is modeled explicitly.
- The naming shift from `qhm_/qnm_` toward `qsm_`/`qss_` for some config-side nodes is worth tracking; it signals different roles within the control-network hierarchy.

## `sources/bpf-next/drivers/interconnect/qcom/sm8650.c`
Purpose: SM8650 interconnect topology with additional hardware-programmable QoS metadata and optional register-map configuration for relevant fabrics.

Important symbols/configuration:
- `icc_regmap_config` is new here; descriptors that need MMIO-backed QoS programming set `.config = &icc_regmap_config`.
- Many nodes attach `struct qcom_icc_qosbox` objects (`qhm_qspi_qos`, `qnm_gpu_qos`, `qnm_video_qos`, etc.) containing port offsets and priority/urgency forwarding fields.
- `qsm_cfg` and `qnm_gemnoc_cnoc` split config vs CNOC-main traffic; `qnm_gemnoc_pcie` is 16-bit wide here.
- New topology details include `alm_ubwc_p_tcu`, `qnm_ubwc_p`, `qnm_apss_noc`, extra I3C and PCIe RSCC config nodes, and a separate `srvc_cnoc_cfg` vs `srvc_cnoc_main`.
- Some descriptors (`aggre1_noc`, `lpass_ag_noc`, `lpass_lpicx_noc`) carry `.config` but no BCMs, showing the generic driver supports per-fabric combinations of QoS programming and RPMh voting.

Dependencies/integration:
- Pulls in `icc-common.h`, `icc-rpmh.h`, and `dt-bindings/interconnect/qcom,sm8650-rpmh.h`.
- The shared runtime must understand both QoS programming and BCM voting; this file supplies register offsets and descriptor-level regmap config for that.
- Driver is registered with `core_initcall()`/`module_exit()`.

Risks:
- QoS metadata introduces a second consistency surface beyond graph edges: wrong `port_offsets`, `prio`, or forwarding flags can misprogram hardware even if the topology is structurally correct.
- BCM coverage is selective; some high-bandwidth nodes are represented only by QoS or only by BCM grouping, so reasoning about final bandwidth behavior requires shared-code knowledge.
- `bcm_cn0` mixes config nodes and main-CNOC bridge nodes across 59 entries, which is difficult to audit manually.

Study notes:
- This is the first file in the set where node definitions are not purely topological; they also describe runtime MMIO QoS programming.
- Good anchors for understanding the model are `sm8650_aggre1_noc`/`sm8650_config_noc`/`sm8650_gem_noc`: they show how `.config`, `qosbox`, and BCM voting layer together.

## `sources/bpf-next/drivers/interconnect/qcom/sm8750.c`
Purpose: SM8750 NoC description for the RPMh interconnect driver, structurally similar to SM8650 but without local QoS-box/regmap programming in the visible code.

Important symbols/configuration:
- Defines the same main fabric families as SM8650: aggregation NoCs, `config_noc`, `cnoc_main`, GEM, LPASS AG/low-power fabrics, MMSS, NSP, PCIe ANOC, system, and MC virtual.
- Notable new/renamed nodes include `qxm_soccp` / `qhs_soccp`, `qhs_eva_cfg`, `qnm_camnoc_nrt_icp_sf`, `qnm_camnoc_rt_cdm_sf`, `qnm_video_eva`, `qnm_video_mvp`, and `qxs_modem_boot_imem`.
- `chm_apps` now has 4 channels and links to `chs_ubwc_p`, exposing UBWC participation directly in the APPSS path.
- `bcm_ubw0` is introduced specifically for `qnm_ubwc_p`, and GEM NoC BCMs include it alongside `bcm_sh0`/`bcm_sh1`.

Dependencies/integration:
- Depends on `dt-bindings/interconnect/qcom,sm8750-rpmh.h`, `bcm-voter.h`, and `icc-rpmh.h`.
- Uses the generic RPMh probe/remove and standard OF compatible dispatch.
- Unlike SM8650, there is no visible `.config` regmap hookup or per-node `qosbox` data in this file.

Risks:
- It inherits the usual manual graph/index risks and adds more specialized multimedia/video nodes, increasing the chance of binding/index mismatches.
- `bcm_cn0` and `bcm_cn1` split config-related coverage; reviewers must verify no important config slave is unintentionally omitted from both.
- Single-endpoint PCIe (`xs_pcie`, `xm_pcie3`) replaces dual-port variants, so code copied from earlier SoCs would be easy to adapt incorrectly.

Study notes:
- This file looks like a simplification/refinement of SM8650 rather than a pure superset: QoS programming data is absent, PCIe is single-ended, and UBWC is modeled with an explicit sink/source pair (`qnm_ubwc_p` / `chs_ubwc_p`).
- `cnoc_main` is the main place to study secure/control-only resources such as boot IMEM and SOCCP routing.

## `sources/bpf-next/drivers/interconnect/qcom/smd-rpm.c`
Purpose: small runtime wrapper that exposes Qualcomm RPM-over-SMD transport services to interconnect code, distinct from the large SoC topology tables above.

Important symbols/configuration:
- Global `icc_smd_rpm` caches the RPM SMD handle obtained from the parent device.
- `struct icc_rpm_smd_req` is the wire-format payload for bandwidth requests: key, size, value, all little-endian.
- `RPM_KEY_BW` is the bandwidth request key used by `qcom_icc_rpm_smd_send()`.
- Exported helpers:
  - `qcom_icc_rpm_smd_available()` reports whether transport is bound.
  - `qcom_icc_rpm_smd_send()` sends a generic bandwidth vote.
  - `qcom_icc_rpm_set_bus_rate()` sends RPM clock-rate votes using `struct rpm_clk_resource`; branch clocks are coerced to boolean on/off.

Dependencies/integration:
- Depends on `linux/soc/qcom/smd-rpm.h` and local `icc-rpm.h`.
- Intended as a proxy/transport shim: topology drivers or shared ICC RPM code can call the exported helpers once the `icc_smd_rpm` platform device has probed.
- Probe expects `dev_get_drvdata(pdev->dev.parent)` to return a valid `qcom_smd_rpm` handle.

Risks:
- Single global transport pointer means ordering matters; callers must honor `qcom_icc_rpm_smd_available()` or handle absence.
- There is no locking or refcounting visible here; correctness depends on driver lifetime/order guarantees from the platform framework.
- `qcom_icc_rpm_set_bus_rate()` assumes `rpm_clk_resource` fields are valid and transport-ready; this file does not validate them.

Study notes:
- This is the only file here with real imperative logic rather than topology declarations.
- Endianness handling is explicit via `cpu_to_le32()`, which is relevant if studying RPM ABI layout or transport compatibility.
