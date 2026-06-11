# Research: sources/bpf-next/drivers/net/netdevsim/dev.c

Source group: `group-002689-d345d0468d85`
Grouped report: `Docs/researches/groups/group-002689-d345d0468d85_research.md`

## `sources/bpf-next/drivers/net/netdevsim/dev.c`
- Purpose: core netdevsim device implementation around devlink, port lifecycle, debugfs, snapshots, traps, eswitch mode, devlink params/resources, reload, VF configuration, and per-port netdevsim instance creation.
- Important symbols: `nsim_drv_probe()` builds the devlink instance, registers resources/params/regions/traps/debugfs/BPF device/psample/hwstats, then creates PF ports; `nsim_dev_reload_create()` / `nsim_dev_reload_destroy()` define reload-time teardown/rebuild; `__nsim_dev_port_add()` / `__nsim_dev_port_del()` register devlink ports, per-port debugfs, `nsim_create()` netdevices, and VF rate leaves; `nsim_drv_configure_vfs()` toggles VF count and syncs switchdev/legacy eswitch mode; `nsim_dev_traps_init()` creates simulated devlink traps and periodic trap reporting; `nsim_dev_flash_update()` simulates firmware flashing progress; rate and trap callbacks populate the `devlink_ops`.
- Dependencies: devlink core across many subfeatures (resources, params, regions, traps, rates, reload, eswitch), debugfs, workqueues, random data generation, per-port helper functions from other netdevsim files, and devlink-port-backed `nsim_create()/nsim_destroy()`.
- Integration role: central orchestration layer that turns a synthetic bus device into a fully featured simulated networking ASIC/control-plane target for kernel selftests.
- Risks: initialization/teardown depth is large and highly ordered; reload and remove paths must unwind many subsystems consistently; trap reporting runs periodically and takes devlink locks; VF/eswitch transitions dynamically add/remove ports and rate nodes.
- Study notes: read in layers: probe/remove skeleton, then port add/del, then devlink features (resources/params/regions/traps/rates), then reload. The debugfs tree is extensive and doubles as a fault-injection surface.
