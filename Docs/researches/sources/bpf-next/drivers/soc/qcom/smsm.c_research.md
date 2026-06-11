# Research: sources/bpf-next/drivers/soc/qcom/smsm.c

Source group: `group-003293-c7db378656bd`
Grouped report: `Docs/researches/groups/group-003293-c7db378656bd_research.md`

## `sources/bpf-next/drivers/soc/qcom/smsm.c`
Purpose: Qualcomm SMSM driver for cross-processor single-bit state exchange over SMEM, with outgoing bit updates, subscription-based remote kicks, and inbound IRQ fanout via irqdomains.

Important symbols/configuration: `struct qcom_smsm` owns shared-memory pointers, host/entry tables, and mailbox/syscon interrupt transport; `smsm_update_bits()` is the exported `qcom_smem_state_ops.update_bits`; `smsm_intr()` compares `remote_state` against `last_value` and cascades nested IRQs; `smsm_mask_irq()/smsm_unmask_irq()/smsm_set_irq_type()` manipulate subscription bits and edge policy; `smsm_get_size_info()` reads optional SMEM sizing (`SMEM_SMSM_SIZE_INFO`) and falls back to `SMSM_DEFAULT_NUM_ENTRIES/HOSTS`.

Dependencies/integration: Depends on Qualcomm SMEM/SMEM-state APIs, DT child nodes for local state and interrupt-controller entries, mailbox or syscon IPC backends, Linux irqdomain/nested IRQ infrastructure. `qcom_smsm_probe()` allocates/gets shared SMEM regions, registers the local state provider, and instantiates per-remote inbound interrupt domains.

Risks/study notes: Shared-memory indexing is subtle: `states + local_host` and `intr_mask + row * num_hosts` assume SMSM layout correctness. Ordering matters: `wmb()` after writing local state ensures kicks are not observed before state. Probe/unwind mixes mailbox and irqdomain cleanup paths; verify DT `reg` values stay within `num_entries`. `last_value` is updated with `xchg()` in IRQ path but bit-level updates in `unmask` are lockless.
