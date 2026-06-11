# Research: sources/bpf-next/drivers/net/ethernet/ti/cpsw_switchdev.h

Source group: `group-002666-ff34af773877`
Grouped report: `Docs/researches/groups/group-002666-ff34af773877_research.md`

## `sources/bpf-next/drivers/net/ethernet/ti/cpsw_switchdev.h`
- Tiny header exposing switchdev integration entry points for the new driver.
- Important symbols: `cpsw_port_dev_check`, `cpsw_switchdev_register_notifiers`, and `cpsw_switchdev_unregister_notifiers`.
- Integration/risk notes: the small API surface is intentional; most switchdev logic stays in the `.c` file. `cpsw_port_dev_check()` is the key gate that prevents switchdev callbacks from running on non-switch-mode or legacy-driver netdevs.
