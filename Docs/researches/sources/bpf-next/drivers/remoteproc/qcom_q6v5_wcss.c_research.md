# Research: sources/bpf-next/drivers/remoteproc/qcom_q6v5_wcss.c

Source group: `group-003136-9e04156a17ca`
Grouped report: `Docs/researches/groups/group-003136-9e04156a17ca_research.md`

## `sources/bpf-next/drivers/remoteproc/qcom_q6v5_wcss.c`
- Purpose: Qualcomm WCSS Hexagon remoteproc loader with separate handling for IPQ8074-style and QCS404-style wireless subsystems.
- Important symbols/configuration: `struct wcss_data` describes firmware name, crash SMEM ID, reset requirements, sysmon naming, selected `rproc_ops`, and whether forced stop is required. `struct q6v5_wcss` holds MMIO bases, halt offsets, a large set of QCS404 clocks/regulators/resets, and embedded `qcom_q6v5`. `q6v5_wcss_start()` uses `qcom_q6v5_prepare()`, deasserts resets, programs TCSR and EVB boot address, then calls `q6v5_wcss_reset()`. QCS404 has its own deeper power-on/shutdown sequence (`q6v5_wcss_qcs404_power_on()`, `q6v5_qcs404_wcss_shutdown()`).
- Dependencies: Common Q6V5 helper, MDT loader, reset controls, syscon/regmap halt registers, reserved memory, optional sysmon/GLINK/PDM/SSR subdevices.
- Integration role: Platform driver for WCSS PIL targets; exposes boot/stop logic through remoteproc with two distinct `rproc_ops` tables (`q6v5_wcss_ipq8074_ops`, `q6v5_wcss_qcs404_ops`).
- Risks and study notes: Resource cleanup in `q6v5_wcss_remove()` looks asymmetric relative to probe; only PDM subdev removal is explicit there. Powerdown is highly sequence-sensitive, especially the SSCAON flow and Q6 BHS/memory shutdown. `qcom_q6v5_prepare()` return value is ignored in both start paths, which is noteworthy if ICC/load-state setup can fail.
