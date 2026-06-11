# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_cn9k.c

Source group: `group-002531-34194a25e13e`
Grouped report: `Docs/researches/groups/group-002531-34194a25e13e_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeon_ep_vf/octep_vf_cn9k.c`
Purpose: CN93/CN98 VF hardware backend implementing `octep_vf_hw_ops`. Key symbols/config: queue reset/setup helpers, mailbox register setup, queue-0 mailbox piggyback handling in `octep_vf_ioq_intr_handler_cn93()`, interrupt enable/disable, read-index update, and `octep_vf_device_setup_cn93()`. Dependencies/integration: programs register constants from `octep_vf_regs_cn9k.h`, fills the ops table consumed by `octep_vf_main.c`, and reads config through `CFG_GET_*` macros. Risks/study notes: several setup paths busy-wait on hardware `IDLE` bits, mailbox delivery is coupled to queue 0 interrupt traffic, and direct CSR bit twiddling means register-map accuracy is critical.
