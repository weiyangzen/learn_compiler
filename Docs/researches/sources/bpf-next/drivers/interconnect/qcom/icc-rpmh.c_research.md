# Research: sources/bpf-next/drivers/interconnect/qcom/icc-rpmh.c

Source group: `group-002039-28d6171f28f2`
Grouped report: `Docs/researches/groups/group-002039-28d6171f28f2_research.md`

## `sources/bpf-next/drivers/interconnect/qcom/icc-rpmh.c`
Shared RPMh-backed Qualcomm interconnect implementation. It wires Linux ICC provider callbacks to Qualcomm BCM voting and optional QoS register programming.

Important symbols: `qcom_icc_set_qos()` writes `QOSGEN_MAINCTL_LO()` fields via `regmap_update_bits()` using `QOS_DISABLE_MASK`, `QOS_DFLT_PRIO_MASK`, and `QOS_SLV_URG_MSG_EN_MASK`; `qcom_icc_pre_aggregate()` clears per-bucket `sum_avg`/`max_peak` and stages node BCMs in the voter; `qcom_icc_aggregate()` sums average bandwidth, tracks peak bandwidth, and applies `node->init_avg/init_peak` as per-bucket floors; `qcom_icc_set()` commits votes with `qcom_icc_bcm_voter_commit()`; `qcom_icc_bcm_init()` pulls BCM address/aux data from command DB and back-links nodes to BCMs; `qcom_icc_rpmh_probe()` builds the provider from a `qcom_icc_desc`, optionally maps QoS registers and clocks, registers the provider, and populates child NoC devices.

Dependencies and integration: depends on Linux ICC core, `regmap`, bulk clocks, device tree match data, Qualcomm command DB, and the BCM voter helper layer from `bcm-voter.h`. All RPMh SoC files in this subset feed static `qcom_icc_desc` data into this probe path.

Risks: `qcom_icc_rpmh_probe()` calls `qcom_icc_bcm_init()` in a loop without checking its return value, so command-DB failures can be logged but not stop probe from continuing. QoS setup is explicitly best-effort: missing regmap/clocks or programming failures only skip QoS, not provider registration. `qcom_icc_bcm_init()` appends BCM pointers into fixed-size `qn->bcms[]` with no visible bounds check.

Study notes: this is the core file to read first for RPMh platforms; the SoC files are mostly declarative data consumed here.
