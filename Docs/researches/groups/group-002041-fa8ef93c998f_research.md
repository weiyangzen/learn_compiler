## `sources/bpf-next/drivers/interconnect/qcom/qcs8300.c`
- Purpose: full RPMh-backed Qualcomm NoC topology description for QCS8300, split into many fabrics (`aggre1/2`, `config`, `dc`, `gem`, `gpdsp`, `lpass`, `mc`, `mmss`, `nspa`, `pcie`, `system`) and registered as one platform driver.
- Important symbols/config: hundreds of `static struct qcom_icc_node` definitions encode bus widths, channel counts, optional `qcom_icc_qosbox` settings, and `link_nodes`; `qcom_icc_bcm` groups nodes into votable clock/bandwidth buckets; each fabric gets a `qcom_icc_desc` plus `regmap_config` with fabric-specific `max_register`, and some set `.qos_requires_clocks = true`.
- Dependencies: Linux interconnect framework headers, DT IDs from `qcom,qcs8300-rpmh.h`, Qualcomm helpers from `bcm-voter.h` and `icc-rpmh.h`; probe/remove are delegated to `qcom_icc_rpmh_probe` / `qcom_icc_rpmh_remove`.
- Integration role: this file is the SoC-specific data table that binds DT compatibles like `"qcom,qcs8300-gem-noc"` to the correct `qcom_icc_desc`, letting generic RPMh interconnect code expose paths and vote BCMs.
- Risks: the file is highly table-driven and manually counted (`num_links`, `num_nodes`, array index initializers); mistakes here silently mis-wire topology or QoS. Large CN/MM/SN BCM memberships and repeated QoS port offsets are especially drift-prone during SoC revisions.
- Study notes: compare `qcs8300_*_noc` descriptors first, then trace one path end-to-end via `*_nodes[]` indices to node definitions and BCM membership; QCS8300 closely follows the newer Qualcomm pattern with per-fabric regmaps and `icc_sync_state`.

## `sources/bpf-next/drivers/interconnect/qcom/qdu1000.c`
- Purpose: smaller QDU1000 RPMh NoC description covering four fabrics only: `clk_virt`, `gem_noc`, `mc_virt`, and `system_noc`.
- Important symbols/config: node graph is simpler than newer automotive/mobile SoCs and notably lacks visible per-node QoS boxes and per-fabric `regmap_config`; the key exported descriptors are `qdu1000_clk_virt`, `qdu1000_gem_noc`, `qdu1000_mc_virt`, and `qdu1000_system_noc`.
- Dependencies: DT IDs from `qcom,qdu1000-rpmh.h`; helper headers include `icc-common.h` in addition to `bcm-voter.h`/`icc-rpmh.h`; probe uses a local `qnoc_probe()` wrapper around `qcom_icc_rpmh_probe()` only to log failures.
- Integration role: maps `"qcom,qdu1000-*"` compatibles to topology descriptors and BCM sets, with the generic RPMh provider doing the actual framework registration.
- Risks: because this file omits explicit regmap/QoS config in the visible code, behavior depends more heavily on generic defaults in shared code. `bcm_cn0` is a large mixed bucket spanning config, memory-side, and endpoint nodes, so bad membership edits can affect unrelated bandwidth votes.
- Study notes: this is a good contrast file against `qcs8300`/`sa8775p`; the same architectural pattern is present, but with fewer fabrics, less QoS detail, and no `icc_sync_state` hook in the driver struct.

## `sources/bpf-next/drivers/interconnect/qcom/sa8775p.c`
- Purpose: large SA8775P RPMh NoC driver for an automotive-class SoC, structurally similar to QCS8300 but with more endpoints and dual NSP blocks (`nspa` and `nspb`).
- Important symbols/config: extensive node set with QoS boxes on performance-sensitive masters; major descriptors include `sa8775p_aggre1_noc`, `aggre2_noc`, `config_noc`, `dc_noc`, `gem_noc`, `gpdsp_anoc`, `lpass_ag_noc`, `mc_virt`, `mmss_noc`, `nspa_noc`, `nspb_noc`, `pcie_anoc`, `system_noc`; BCMs include extra `bcm_gnb0`, `bcm_nsb0`, `bcm_nsb1`.
- Dependencies: DT enums from `qcom,sa8775p-rpmh.h`; shared Qualcomm RPMh interconnect plumbing from `bcm-voter.h` and `icc-rpmh.h`; driver uses `qcom_icc_rpmh_probe/remove` and `icc_sync_state`.
- Integration role: supplies the SoC topology and register windows for each NoC block, including separate descriptors for duplicated compute subsystems and more display/video/peripheral channels than QCS8300.
- Risks: duplicated subsystems raise consistency risk: `compute0/compute1`, `dsp0/dsp1`, `nspa/nspb`, extra QUP and USB/UFS/display variants all require aligned enum indices, BCM grouping, and link topology. `dc_noc_bcms[]` is explicitly empty, so any future expectation of BCM voting there would need careful review.
- Study notes: treat this as “QCS8300 plus one more compute/display/peripheral slice”; the clearest anchors are the descriptor arrays, then the paired NSPA/NSPB sections and the expanded `config_noc_nodes[]` coverage.

## `sources/bpf-next/drivers/interconnect/qcom/sar2130p.c`
- Purpose: SAR2130P RPMh NoC description with a more compact fabric split (`clk_virt`, `config`, `gem`, `lpass`, `mc`, `mmss`, `nsp`, `pcie`, `system`) and explicit reusable QoS objects.
- Important symbols/config: one shared `icc_regmap_config` is reused by all visible descriptors; many nodes reference separately named `const struct qcom_icc_qosbox` objects instead of inline literals; several BCMs use `enable_mask = BIT(0)` or `BIT(3)` to express hardware vote bits.
- Dependencies: includes `icc-common.h`, `icc-rpmh.h`, `bcm-voter.h`, and DT bindings from `qcom,sar2130p-rpmh.h`; driver again uses `qcom_icc_rpmh_probe/remove` with `icc_sync_state`.
- Integration role: defines the SAR2130P interconnect graph and vote groupings, including dedicated NSP, LPASS, MMSS, and PCIe fabrics, while centralizing register access policy via the shared regmap config.
- Risks: shared `icc_regmap_config` reduces repetition but hides per-fabric register-range differences visible in other SoCs; if a fabric needs a distinct `max_register`, this file has no visible per-fabric override. Reused QoS objects make edits cleaner, but mismatched port offsets or copied priorities can affect multiple hotspots.
- Study notes: follow the named QoS objects first; they are the main difference from the inline-initializer style in `qcs8300`/`sa8775p`. The visible includes `io.h`, `of_device.h`, and `sort.h`, but the core logic shown here remains almost entirely declarative.

## `sources/bpf-next/drivers/interconnect/qcom/sc7180.c`
- Purpose: older-style SC7180 interconnect description for many fabrics (`aggre1/2`, `camnoc_virt`, `compute`, `config`, `dc`, `gem`, `mc`, `mmss`, `npu`, `qup`, `system`) using the same Qualcomm interconnect framework but a leaner schema.
- Important symbols/config: node definitions mostly omit visible QoS/regmap metadata and focus on topology (`channels`, `buswidth`, `link_nodes`); BCM coverage is broad and includes virtual fabrics like `camnoc_virt` and `qup_virt`; driver uses `module_platform_driver()` instead of explicit init/exit functions.
- Dependencies: DT IDs come from `qcom,sc7180.h` rather than an `*-rpmh.h` header; shared dependencies are `bcm-voter.h` and `icc-rpmh.h`.
- Integration role: binds `"qcom,sc7180-*"` compatibles to declarative topology/BCM descriptors so the common RPMh provider can expose bandwidth paths for storage, display, GPU, NPU, camera, and system traffic.
- Risks: this older table style relies heavily on raw topology arrays and BCM assignment with less explicit per-node QoS context in the visible code, so intent is harder to audit. Some BCMs mix config-space and data-path endpoints, and virtual fabrics (`camnoc_virt`, `compute_noc`, `npu_noc`) are easy places for enum/index drift.
- Study notes: start from descriptor arrays rather than raw node declarations; SC7180 is useful as a baseline for how later files evolved toward per-fabric regmaps, more explicit QoS metadata, and more granular SoC partitioning.
