# Research: sources/bpf-next/include/linux/soc/qcom/irq.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/qcom/irq.h`
- Purpose: Qualcomm-specific IRQ-domain wakeup classification helpers.
- Important symbols: `GPIO_NO_WAKE_IRQ`, domain-flag definitions `IRQ_DOMAIN_FLAG_QCOM_PDC_WAKEUP` and `_MPM_WAKEUP`, and `irq_domain_qcom_handle_wakeup()`.
- Dependencies/integration: extends generic `irq_domain` flags to differentiate whether wake configuration happens at TLMM or PDC/MPM layers.
- Risks/study notes: flags reuse `IRQ_DOMAIN_FLAG_NONCORE << n`, so compatibility depends on no conflicting local consumers.
