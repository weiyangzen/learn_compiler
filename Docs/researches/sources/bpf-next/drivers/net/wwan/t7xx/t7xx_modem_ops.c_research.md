# Research: sources/bpf-next/drivers/net/wwan/t7xx/t7xx_modem_ops.c

Source group: `group-002923-8e9c6c19b6a2`
Grouped report: `Docs/researches/groups/group-002923-8e9c6c19b6a2_research.md`

## `sources/bpf-next/drivers/net/wwan/t7xx/t7xx_modem_ops.c`
- Purpose: High-level modem lifecycle and handshake engine above PCIe/MHCCIF/CLDMA. Handles exception flow, boot/runtime feature handshake, resets, workqueue-driven HS2 processing, and overall modem init/exit.
- Important symbols: `t7xx_pci_mhccif_isr()` routes MHCCIF bits into FSM commands/events; `struct feature_query` and `struct mtk_runtime_feature` exchange HS1/HS3 runtime capability data; `t7xx_md_exception_handshake()` sequences exception stages; `t7xx_md_init()/t7xx_md_exit()/t7xx_md_reset()` own subsystem startup/teardown.
- Dependencies/integration: Sits at the center of the t7xx stack: CLDMA, port proxy, netdev (`t7xx_ccmni_init()`), FSM (`t7xx_state_monitor`), PCI reset/reprobe, MHCCIF, and ACPI or FLR/PLDR reset paths.
- Risks: Handshake/event logic mixes workqueues, spinlocks, and event lists; a lost event or stale `exp_id` bit can stall boot. `t7xx_prepare_device_rt_data()` computes `rt_data_len` only for features not marked `MUST_BE_SUPPORTED`; that is protocol-specific and worth rechecking against firmware expectations.
- Study notes: The control flow is: PCI/MHCCIF interrupt -> FSM state change/workqueue -> HS1 query (`CTL_ID_HS1_MSG`) -> HS2 event parsing -> HS3 reply -> `ready=true`. Exception recovery reuses separate CLDMA stop/reset/start phases.
