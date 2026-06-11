# Research: sources/bpf-next/drivers/interconnect/qcom/glymur.c

Source group: `group-002038-f52b20601ca5`
Grouped report: `Docs/researches/groups/group-002038-f52b20601ca5_research.md`

## `sources/bpf-next/drivers/interconnect/qcom/glymur.c`
- Purpose: static RPMh NoC topology description for Qualcomm Glymur, with some runtime adjustments for compatible variants such as Mahua.
- Important symbols/configuration: same pattern as `eliza.c` but also provides per-fabric `regmap_config`s and a custom `glymur_qnoc_probe()` that mutates selected node/channel/buswidth/table entries based on `device_is_compatible()`. Descriptors attach QoS clock requirements, BCM sets, and node tables for many subfabrics.
- Dependencies/integration: plugs into the unseen `qcom_icc_rpmh_probe/remove` backend; relies on `bcm-voter.h`, `icc-rpmh.h`, DT binding IDs, and regmap-backed QoS programming.
- Risks/study notes: the probe mutates global static structures in place, which is simple but means variant behavior is not isolated per instance. Like `eliza.c`, the main study task is mapping static topology/QoS/BCM data to the common RPMh backend.
