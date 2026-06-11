# Research: sources/bpf-next/net/devlink/devl_internal.h

Source group: `group-004054-db5c3c9e6e1c`
Grouped report: `Docs/researches/groups/group-004054-db5c3c9e6e1c_research.md`

## `sources/bpf-next/net/devlink/devl_internal.h`
- Purpose: internal shared header for devlink core/submodules: central `struct devlink`, registration/assertion macros, netlink helpers, dump state, and cross-module prototypes.
- Important symbols/configuration:
  - `struct devlink`: xarrays for ports/params/snapshots/nested relations; many feature lists; lock/refcount/RCU-work; reload stats; embedded flexible `priv`.
  - Registration model: `DEVLINK_REGISTERED`, `ASSERT_DEVLINK_REGISTERED()`, `ASSERT_DEVLINK_NOT_REGISTERED()`, `devl_is_registered()`.
  - Netlink plumbing: `devlink_nl_put_handle()`, notify helpers, `struct devlink_nl_dump_state`, `devlink_get_from_attrs_lock()`, `devlink_nl_dumpit()`.
  - Reload contract: `devlink_reload_supported()`, `devlink_reload_actions_valid()`, `devlink_reload()`.
- Dependencies: generic netlink, rtnetlink, xarray, RDMA headers, networking namespaces, and generated `netlink_gen.h`.
- Integration role: this header is the glue between `core.c`, `netlink.c`, `dev.c`, `dpipe.c`, `health.c`, `linecard.c`, and other devlink feature files.
- Risks/study notes:
  - The comments define the subsystem’s most important concurrency rule: before registration, instance setup is private; after registration, user and driver access are concurrent.
  - `DEVLINK_RELOAD_STATS_ARRAY_SIZE` depends on enum-style `__MAX` constants; consumers in `dev.c` index this as a flattened matrix.
  - `devlink_nl_put_handle()` makes `BUS_NAME` + `DEV_NAME` + `INDEX` the canonical user ABI handle tuple.
