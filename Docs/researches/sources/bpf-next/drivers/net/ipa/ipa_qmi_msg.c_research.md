# Research: sources/bpf-next/drivers/net/ipa/ipa_qmi_msg.c

Source group: `group-002685-3c7c12c5eebb`
Grouped report: `Docs/researches/groups/group-002685-3c7c12c5eebb_research.md`

## `sources/bpf-next/drivers/net/ipa/ipa_qmi_msg.c`
- Pure message-schema file: defines `qmi_elem_info` arrays for all IPA QMI request/response/indication payloads and nested structs.
- Important symbols: encoder tables for `ipa_indication_register_*`, `ipa_driver_init_complete_*`, `ipa_init_complete_ind`, nested memory descriptors (`ipa_mem_bounds`, `ipa_mem_array`, `ipa_mem_range`), and the large `ipa_init_modem_driver_req/rsp`.
- Study notes: this is ABI-relevant serialization metadata; TLV IDs and field ordering must stay aligned with the modem-side QMI contract.
