# Research: sources/bpf-next/drivers/interconnect/qcom/icc-rpm.c

Source group: `group-002038-f52b20601ca5`
Grouped report: `Docs/researches/groups/group-002038-f52b20601ca5_research.md`

## `sources/bpf-next/drivers/interconnect/qcom/icc-rpm.c`
- Purpose: common Qualcomm SMD RPM backend implementing QoS register programming, bandwidth aggregation by RPM state buckets, RPM bus votes, bus-clock scaling, and generic provider probe/remove.
- Important symbols/configuration: QoS helpers handle QNOC/BIMC/NoC register formats; `qcom_icc_pre_bw_aggregate()` zeros per-state sums, `qcom_icc_bw_aggregate()` distributes votes by `tag` buckets (defaulting to `RPM_ALWAYS_TAG`), `qcom_icc_calc_rate()` converts aggregate bandwidth to per-node/per-provider clock rates, and `qcom_icc_set()` sends RPM master/slave requests plus provider/node clock votes. `qnoc_probe()` allocates `qcom_icc_provider`, optional regmap, clocks, creates nodes/links, applies AP-owned QoS once, registers the provider, and optionally populates child devices.
- Dependencies/integration: depends on generic ICC core, SMD RPM transport helpers declared in `icc-rpm.h`, regmap, clocks, OF match data, and Qualcomm-specific node descriptors from per-SoC files.
- Risks/study notes: many behaviors are backend-type dependent (`QCOM_ICC_BIMC/QNOC/NOC`); studying `qcom_icc_set()` is key because it mixes aggregation, firmware votes, provider bus clock votes, and node-specific clock votes. Probe-time QoS programming happens before provider registration and with interface clocks temporarily enabled, which is an important hardware requirement.
