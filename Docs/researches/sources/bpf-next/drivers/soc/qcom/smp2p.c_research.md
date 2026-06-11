# Research: sources/bpf-next/drivers/soc/qcom/smp2p.c

Source group: `group-003292-1fbd472e4e92`
Grouped report: `Docs/researches/groups/group-003292-1fbd472e4e92_research.md`

## `sources/bpf-next/drivers/soc/qcom/smp2p.c`
- Purpose: Shared Memory Point-to-Point driver implementing one-word named channels between processors, with outbound state providers and inbound interrupt domains.
- Important symbols/configuration: on-wire/shared-memory ABI is `struct smp2p_smem_item` with `SMP2P_MAX_ENTRY=16`, fixed-name slots, version/features, and SSR bits. `struct smp2p_entry` models one named signal and may expose an IRQ domain or a `qcom_smem_state`.
- Dependencies: SMEM allocation/get APIs, mailbox or syscon IPC kick path, IRQ domains/nested IRQs, SMEM state registry, DT properties `qcom,smem`, `qcom,local-pid`, `qcom,remote-pid`, and child-node `qcom,entry-name`.
- Integration role: inter-processor notification/state fabric. Outbound entries become state providers for other drivers; inbound entries become 32-line virtual interrupt controllers.
- Risks: shared-memory negotiation/versioning is fragile and firmware-coupled. `qcom_smp2p_notify_in()` matches names by scanning new valid entries and assumes fixed-size names are well-formed enough for `strcmp()` after local copy. Remove/unwind clears `out->valid_entries` but does not reclaim SMEM allocation, consistent with SMEM’s allocate-only model.
- Study notes: version negotiation is asymmetric: local side initializes v2 unless remote already exposed a lower supported version. SSR acknowledgement is implemented purely through flag toggling and kicks, with cached bit state in `ssr_ack`.
