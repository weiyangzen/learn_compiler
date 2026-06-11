# Research: sources/bpf-next/drivers/interconnect/qcom/icc-rpm.h

Source group: `group-002038-f52b20601ca5`
Grouped report: `Docs/researches/groups/group-002038-f52b20601ca5_research.md`

## `sources/bpf-next/drivers/interconnect/qcom/icc-rpm.h`
- Purpose: shared header for the Qualcomm SMD RPM backend’s data model and helpers.
- Important symbols/configuration: defines `struct rpm_clk_resource`, `struct qcom_icc_provider`, `struct qcom_icc_qos`, `struct qcom_icc_node`, and `struct qcom_icc_desc`; exposes enum `qcom_icc_type`, QoS mode constants, common clock-resource externs, and backend probe/RPM transport declarations.
- Dependencies/integration: consumed by `icc-rpm.c`, `icc-rpm-clocks.c`, and SoC topology files; bridges generic ICC concepts to Qualcomm-specific firmware and QoS metadata.
- Risks/study notes: `qcom_icc_node` carries both topology (`links`) and live aggregate state (`sum_avg/max_peak`, `bus_clk_rate`), so static node tables are mutated at runtime. Distinguish this SMD RPM model from the unseen RPMh model used by `eliza.c`/`glymur.c`; they share concepts but not necessarily structures.
