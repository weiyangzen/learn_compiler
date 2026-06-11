# Research: sources/bpf-next/drivers/dpll/dpll_netlink.c

Source group: `group-001277-b8bd24544d36`
Grouped report: `Docs/researches/groups/group-001277-b8bd24544d36_research.md`

## `sources/bpf-next/drivers/dpll/dpll_netlink.c`
Purpose: generic-netlink control plane for the kernel DPLL framework, covering device/pin lookup, GET/SET paths, dump iteration, and multicast notifications. Important symbols: `dpll_device_get_one()`, `dpll_cmd_pin_get_one()`, `dpll_*_event_send()`, `dpll_*_set()` helpers, `dpll_pre_doit()/post_doit()`, `dpll_pin_pre_doit()/post_doit()`, and availability gating via `dpll_pin_available()` plus global xarrays and `dpll_lock`. Integration: depends on driver-provided `dpll_device_ops`/`dpll_pin_ops`, generated family/policies from `dpll_nl.*`, and UAPI attrs in `<uapi/linux/dpll.h>`; risks are many multi-object update paths with manual rollback, feature behavior that silently depends on optional ops, and dump/event correctness hinging on lock discipline and xarray registration marks. Study notes: track one full attribute lifecycle from policy to `*_set()` callback to notification, and note compatibility handling such as legacy PPM vs PPT FFO export.
