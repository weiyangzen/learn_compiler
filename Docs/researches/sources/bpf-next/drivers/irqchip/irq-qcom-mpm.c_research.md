# Research: sources/bpf-next/drivers/irqchip/irq-qcom-mpm.c

Source group: `group-002061-fd08865ecdb5`
Grouped report: `Docs/researches/groups/group-002061-fd08865ecdb5_research.md`

## `sources/bpf-next/drivers/irqchip/irq-qcom-mpm.c`
- Purpose: Qualcomm MPM wakeup controller driver, programming a vMPM shadow register block and bridging wakeup pins to a parent interrupt domain.
- Important symbols: `struct qcom_mpm_priv` holds register mapping, mailbox channel, pin→GIC map, irqdomain, and a generic PM domain; `qcom_mpm_set_type()` updates rising/falling/polarity bitmaps and normalizes parent trigger type; `qcom_mpm_handler()` replays pending wakeup state after resume; `mpm_pd_power_off()` flushes status and notifies RPM via mailbox.
- Dependencies/config: mailbox, genpd, hierarchical irqdomain, DT properties `qcom,mpm-pin-count`, `qcom,mpm-pin-map`, optional `qcom,rpm-msg-ram`, and parent wakeup domain support.
- Integration role: child wake IRQs are mapped by MPM pin number, optionally attached to parent GIC hwirqs, and synchronized with RPM when AP power collapses.
- Risks: duplicate GIC hwirq mappings are only warned and left sparse in `maps`; `qcom_mpm_handler()` assumes resolved mappings exist for pending pins; parent type collapses edge-both to rising and any level to high, matching MPM/GIC limitations.
- Study notes: the interesting part is ownership transfer of vMPM state to firmware/RPM, not just irqdomain plumbing.
