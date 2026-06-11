# Research: sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_vf.c

Source group: `group-002674-12617b4e11ea`
Grouped report: `Docs/researches/groups/group-002674-12617b4e11ea_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_vf.c`
- VF-side mailbox/hardware helper layer. It resets a VF, negotiates mailbox API, submits config requests to the PF, and derives VF link status from PF notifications or local VF status registers.
- Key routines: `wx_reset_hw_vf`, `wx_set_rar_vf`, `wx_update_mc_addr_list_vf`, `wx_set_vfta_vf`, `wx_negotiate_api_version`, `wx_get_queues_vf`, `wx_check_mac_link_vf`.
- Depends on VF register definitions from `wx_vf.h`, shared mailbox ops from `wx_mbx.h`, and PF protocol semantics implemented in `wx_sriov.c`.
- Risks/study notes: mailbox ACK/NACK handling is minimal and assumes PF protocol correctness; `wx_reset_hw_vf` preserves/restores `b4_addr` MSI-X state if present; link checking mixes mailbox-driven PF status with direct register polling, so PF/VF reset races are important.
