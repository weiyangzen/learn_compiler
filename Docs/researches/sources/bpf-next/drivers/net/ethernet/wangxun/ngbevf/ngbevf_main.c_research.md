# Research: sources/bpf-next/drivers/net/ethernet/wangxun/ngbevf/ngbevf_main.c

Source group: `group-002674-12617b4e11ea`
Grouped report: `Docs/researches/groups/group-002674-12617b4e11ea_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/ngbevf/ngbevf_main.c`
- Main 1GbE VF driver: PCI probe/remove, minimal netdev ops, mailbox/VF reset during init, interrupt scheme init, and registration.
- Key routines: `ngbevf_sw_init`, `ngbevf_probe`, `ngbevf_set_num_queues`; netdev ops are mostly shared VF handlers (`wxvf_open`, `wxvf_close`, `wx_set_mac_vf`).
- Depends on `wx_vf.c`, `wx_vf_common.c`, common ethtool setup, and VF mailbox init/reset helpers.
- Risks/study notes: queue count is hard-fixed to 1 despite mailbox support for queue discovery; `ngbevf_sw_init` resets the VF before fully registering netdev, so probe depends on PF being alive and mailbox-responsive.
