# Research: sources/bpf-next/drivers/net/can/dev/netlink.c

Source group: `group-002355-1b17ace6d631`
Grouped report: `Docs/researches/groups/group-002355-1b17ace6d631_research.md`

## `sources/bpf-next/drivers/net/can/dev/netlink.c`
SocketCAN rtnetlink control plane: attribute policies, validation, changelink behavior, and info/xstats serialization for classical CAN, CAN FD, CAN XL, TDC, PWM, restart, termination, and ctrlmode extensions. Key routines are `can_validate()`, `can_ctrlmode_changelink()`, `can_dbt_changelink()`, `can_pwm_changelink()`, `can_fill_info()`, and the exported `can_link_ops`. Dependencies are extensive: it calls into the generic bittiming calculators/validators, driver callbacks (`do_set_*`, `do_get_*`), and the device-state helpers. Study note: this is the policy nexus for user space; most subtle behavior is in inter-feature constraints such as FD vs XL vs TMS vs TDC.
