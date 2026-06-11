# Research: sources/bpf-next/tools/testing/selftests/net/nl_netdev.py

Source group: `group-004650-2d7415ce34d6`
Grouped report: `Docs/researches/groups/group-004650-2d7415ce34d6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/nl_netdev.py`
- Purpose: tests the `netdev` generic netlink family, mainly device dump semantics, NAPI enumeration/threading control, queue reset behavior, and page-pool visibility/lifetime.
- Important symbols/configuration: uses one `NetdevFamily` instance; helper tests `empty_check`, `lo_check`, `dev_dump_reject_attr`, `napi_list_check`, `napi_set_threaded`, `dev_set_threaded`, `nsim_rxq_reset_down`, `page_pool_check`.
- Dependencies: `lib.py`, YNL-generated `NetdevFamily`, `NetdevSimDev`, sysfs `/sys/class/net/.../threaded`, `ip`.
- Integration role: control-plane ABI validation for netdev genetlink and related sysfs interactions, with netdevsim providing deterministic queue/NAPI/page-pool behavior.
- Risks: some checks rely on sysfs writes via `os.system()` rather than structured APIs; page-pool cleanup is time-based and uses busy wait; assumptions about loopback xdp feature arrays being empty are kernel-version-sensitive.
- Study notes: `dev_dump_reject_attr()` is a precise policy test using extack contents; `page_pool_check()` is useful for attached vs detached page-pool lifecycle semantics.
