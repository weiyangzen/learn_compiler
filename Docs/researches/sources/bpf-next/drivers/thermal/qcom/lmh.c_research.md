# Research: sources/bpf-next/drivers/thermal/qcom/lmh.c

Source group: `group-003365-f604293d7500`
Grouped report: `Docs/researches/groups/group-003365-f604293d7500_research.md`

## `sources/bpf-next/drivers/thermal/qcom/lmh.c`
- Purpose: Qualcomm LMH driver that programs firmware-managed thermal/current/reliability algorithms and bridges the LMH interrupt into a Linux child IRQ for cpufreq handling.
- Important symbols/configuration: SCM node/subfunction constants (`LMH_NODE_DCVS`, `LMH_SUB_FN_*`), threshold selectors (`LMH_TH_*`), `lmh_irq_chip`, `lmh_irq_ops`, and `lmh_probe()`’s firmware sequencing.
- Dependencies/integration: heavily depends on Qualcomm SCM firmware services (`qcom_scm_lmh_dcvsh*`), DT thresholds (`qcom,lmh-temp-*-millicelsius`), a `cpus` phandle to derive cluster identity, and Linux irqdomain infrastructure.
- Risks/study notes: cluster selection is hardcoded to CPU IDs `0` and `4`, matching the comment that only specific topologies are currently supported; all child IRQ handling assumes exactly one mapped child interrupt (`irq_find_mapping(..., 0)`), so the irqdomain design is intentionally minimal.
