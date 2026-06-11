# Research: sources/bpf-next/net/ieee802154/sysfs.c

Source group: `group-004062-093acc01d559`
Grouped report: `Docs/researches/groups/group-004062-093acc01d559_research.md`

## `sources/bpf-next/net/ieee802154/sysfs.c`
- Purpose: defines the sysfs class for `wpan_phy` devices and exposes minimal per-phy attributes plus PM suspend/resume hooks.
- Important symbols: `dev_to_rdev()` converts `struct device` to `cfg802154_registered_device`; `SHOW_FMT(index, ...)` exposes `wpan_phy_idx`; `name_show()` exports `dev_name(&wpan_phy->dev)`; `wpan_phy_release()` frees the registered device through `cfg802154_dev_free()`.
- Configuration: `CONFIG_PM_SLEEP` gates `wpan_phy_suspend()`/`wpan_phy_resume()` and `SIMPLE_DEV_PM_OPS`; without it, `.pm` is `NULL`.
- Dependencies: cfg802154 core types, `rdev_suspend()`/`rdev_resume()` from internal ops glue, device model class registration, rtnl locking for PM transitions.
- Integration role: provides the `/sys/class/ieee802154/...` class view for PHY devices and ties device lifetime to cfg802154 allocation/free logic.
- Risks: only two read-only attributes are exported here; more operational state must come from elsewhere. PM callbacks are conditional on driver ops presence and execute under `rtnl_lock()`, so suspend/resume paths depend on lower-layer correctness.
- Study notes: pair this with cfg802154 registration code to see when `wpan_phy.dev` is instantiated and how sysfs naming aligns with netlink/driver-visible PHY identifiers.
