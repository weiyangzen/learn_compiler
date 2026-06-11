# Research: sources/bpf-next/drivers/soc/qcom/pdr_internal.h

Source group: `group-003291-701ffe27742e`
Grouped report: `Docs/researches/groups/group-003291-701ffe27742e_research.md`

## `sources/bpf-next/drivers/soc/qcom/pdr_internal.h`
- Internal protocol header for the PDR helper. It defines QMI message IDs, maximum encoded lengths, request/response/indication structs, and extern `qmi_elem_info` tables used for encode/decode.
- Important symbols/configuration: `SERVREG_*` request IDs, `SERVREG_*_MAX_LEN` constants, `struct servreg_location_entry`, `struct servreg_get_domain_list_*`, `struct servreg_register_listener_*`, `struct servreg_state_updated_ind`, `struct servreg_set_ack_*`, `struct servreg_restart_pd_*`.
- Dependencies/integration: includes `<linux/soc/qcom/pdr.h>` for shared enums and name-length constants; the `.c` implementation relies on these exact sizes and field names for QMI transactions.
- ABI relevance is high: these structs are the on-wire schema for service-registry interactions. Any field-size/layout change must stay aligned with the external service and the corresponding `qmi_elem_info` definitions.
- Study note: this file is the protocol contract, while `pdr_interface.c` is the transport/state machine around it.
