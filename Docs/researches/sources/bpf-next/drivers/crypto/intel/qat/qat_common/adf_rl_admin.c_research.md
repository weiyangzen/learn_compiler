# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_rl_admin.c

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_rl_admin.c`
Purpose/role: translates host SLA objects into firmware admin messages and token/cycle/bandwidth fields, using a DMA buffer for the firmware parameter block. Important symbols: `prep_admin_req_msg()`, `prep_admin_req_params()`, `adf_rl_send_admin_init_msg()`, `adf_rl_send_admin_add_update_msg()`, and `adf_rl_send_admin_delete_msg()`.
Dependencies/integration: sits between `adf_rl.c` and generic admin command transport; uses the calculation helpers from `adf_rl.c` and firmware structs from admin headers. Risks/study notes: every add/update allocates and frees a coherent DMA buffer, so control-plane overhead is per operation; ring-pair IDs are copied as a fixed-width array.
