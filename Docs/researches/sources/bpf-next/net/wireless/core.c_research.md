# Research: sources/bpf-next/net/wireless/core.c

Source group: `group-004154-685cc84cfc00`
Grouped report: `Docs/researches/groups/group-004154-685cc84cfc00_research.md`

## `sources/bpf-next/net/wireless/core.c`
- Purpose: cfg80211 core lifecycle/registration/runtime orchestration for wiphys and wireless devices.
- Important symbols: global registries `cfg80211_rdev_list`, `cfg80211_wq`; constructors/destructors `wiphy_new_nm()`, `wiphy_register()`, `wiphy_unregister()`, `cfg80211_dev_free()`; netdev notifier `cfg80211_netdev_notifier_call()`; work plumbing `wiphy_work_queue()/flush()/cancel()` and delayed/hrtimer variants.
- Dependencies: nl80211, sysfs, debugfs, rfkill, regulatory core, RTNL, per-net ops, and many helpers declared in `core.h`. Many code paths require `wiphy` mutex or RTNL discipline.
- Integration role: owns device naming, validation of driver-advertised capabilities, interface registration/unregistration, namespace moves, event/work execution, rfkill shutdown, and module init/exit sequencing.
- Risks: this file coordinates many asynchronous subsystems; ordering around registration, RCU list visibility, work cancellation, and notifier events is subtle. Capability validation in `wiphy_register()` is extensive and rejects inconsistent driver setups early.
- Study notes: `wiphy_register()` is the main admission-control path for drivers; `cfg80211_netdev_notifier_call()` is the main runtime state machine for interface up/down/unregister transitions.
