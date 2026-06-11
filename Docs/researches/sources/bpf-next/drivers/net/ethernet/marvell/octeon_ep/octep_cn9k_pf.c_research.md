# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep/octep_cn9k_pf.c

Source group: `group-002530-c44c38491521`
Grouped report: `Docs/researches/groups/group-002530-c44c38491521_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep/octep_cn9k_pf.c`
- Purpose: CN93/CN98 PF hardware backend for Octeon EP, wiring queue setup/reset, interrupt handlers, mailbox polling, ring mapping, soft reset, and function-pointer registration.
- Important symbols: `octep_device_setup_cn93_pf()` populates `oct->hw_ops`; `octep_init_config_cn93_pf()` derives queue/SR-IOV limits from hardware; `octep_setup_iq_regs_cn93_pf()` and `octep_setup_oq_regs_cn93_pf()` program queue CSRs.
- Dependencies/integration: depends on `octep_config.h`, `octep_main.h`, and CN9K/CN93 register macros; integrates with NAPI (`napi_schedule_irqoff`), Linux PCI config space for SR-IOV `PCI_SRIOV_FUNC_LINK`, and global workqueues for control mailbox/heartbeat handling.
- Risks: several register waits are busy loops without timeout backoff except doorbell draining; ring/interrupt mapping assumes CSR layouts differ only slightly between CN93 and CN98; reset path explicitly works around firmware-status persistence bugs.
- Study notes: non-IOQ interrupts are mostly acknowledged-and-log handlers, while actual “keep the PF alive” work is OEI and PF/VF mailbox polling; `CTRL_MBOX_SZ` partitions BAR4 space per PF using the SR-IOV function link.
