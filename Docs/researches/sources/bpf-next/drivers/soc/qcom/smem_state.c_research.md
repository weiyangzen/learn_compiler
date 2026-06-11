# Research: sources/bpf-next/drivers/soc/qcom/smem_state.c

Source group: `group-003292-1fbd472e4e92`
Grouped report: `Docs/researches/groups/group-003292-1fbd472e4e92_research.md`

## `sources/bpf-next/drivers/soc/qcom/smem_state.c`
- Purpose: registry/lookup layer for named SMEM-backed state providers, exposing bit-update operations to clients via DT references.
- Important symbols/configuration: `struct qcom_smem_state` stores kref, orphan flag, OF node, private pointer, and ops. Public APIs are `qcom_smem_state_get/put`, devm variant, `qcom_smem_state_register/unregister`, and `qcom_smem_state_update_bits`.
- Dependencies: global list protected by `list_lock`, DT phandle parsing of `qcom,smem-states` and `qcom,smem-state-names`, and provider implementations such as SMP2P outbound entries.
- Integration role: indirection layer decoupling generic consumers from the underlying state transport.
- Risks: unregistered states remain findable until refs drop, using `orphan` to reject updates. Lookup returns `-EPROBE_DEFER` when not found, which is useful but can mask permanent configuration mistakes if callers do not distinguish errors.
- Study notes: provider matching is exact by `device_node *`, not by compatible or name. The ops surface is intentionally tiny: only `update_bits` is supported here.
