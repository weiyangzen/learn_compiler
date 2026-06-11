# Research: sources/bpf-next/drivers/remoteproc/qcom_q6v5_adsp.c

Source group: `group-003136-9e04156a17ca`
Grouped report: `Docs/researches/groups/group-003136-9e04156a17ca_research.md`

## `sources/bpf-next/drivers/remoteproc/qcom_q6v5_adsp.c`
- Purpose: Qualcomm ADSP/CDSP/WPSS remoteproc driver for SoCs that boot these DSPs through direct register programming plus the common `qcom_q6v5` helper.
- Important symbols/configuration: `struct adsp_pil_data` is the SoC descriptor table controlling firmware name, crash SMEM ID, SSR/sysmon names, clock/power-domain lists, IOMMU usage, `auto_boot`, and optional `load_state`. Core runtime state lives in `struct qcom_adsp`. `adsp_start()` sequences `qcom_q6v5_prepare()`, optional SMMU mapping, XO/PD/clock enable, register writes (`RST_EVB_REG`, `CORE_START_REG`, `BOOT_CMD_REG`), then `qcom_q6v5_wait_for_start()`. `adsp_stop()` requests graceful stop, runs a SoC-specific shutdown callback, unmaps carveout, and falls back to `qcom_adsp_pil_handover()` if the remote never signaled handover.
- Dependencies: MDT loader, reserved-memory mapping, IOMMU APIs, PM domains/runtime PM, reset controls, regmap/syscon halt registers, Qualcomm GLINK/PDM/SSR/sysmon subdevices, remoteproc core.
- Integration role: Concrete platform driver bound by `adsp_of_match`; it allocates the `rproc`, loads firmware into reserved memory, registers crash-dump/resource-table handling, and exposes the ADSP-class subsystem to the generic remoteproc framework.
- Risks and study notes: There is significant SoC branching via descriptor data and two shutdown paths (`qcom_wpss_shutdown()` vs `qcom_adsp_shutdown()`). `adsp_map_carveout()` derives an IOVA by combining physical address with SID in upper bits; that ABI is hardware-specific and worth tracing when debugging memory faults. `num_clks` fields in descriptors are not used for enumeration; actual count comes from NULL-terminated `clk_ids`.
