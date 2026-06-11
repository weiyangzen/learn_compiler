# Research: sources/bpf-next/tools/testing/selftests/net/nk_qlease.py

Source group: `group-004650-2d7415ce34d6`
Grouped report: `Docs/researches/groups/group-004650-2d7415ce34d6_research.md`

## `sources/bpf-next/tools/testing/selftests/net/nk_qlease.py`
- Purpose: Python selftest suite for netkit queue leasing semantics across namespaces, devices, queue types, resize operations, deletion/move events, and multiple-lessor/multiple-lessee scenarios.
- Important symbols/configuration: helpers `wait_until()`, `create_netkit()`, `create_netkit_single()`; tests rely on `NetdevFamily.queue_create/queue_get/bind_rx`, `EthtoolFamily.channels_set`, `NetdevSimDev`, and `NetNS/NetNSEnter`; most assertions expect concrete `errno` values.
- Dependencies: `lib.py` test framework, rtnetlink/netdev/ethtool YNL bindings, `ip` command, netdevsim, netkit support.
- Integration role: authoritative behavioral spec for queue-leasing ABI from userspace, including persistence across link flaps and netns moves, cleanup on device/netns destruction, and capacity constraints.
- Risks: very stateful and environment-dependent; many tests create/delete netns and devices asynchronously, so `wait_until()` guards matter; correctness depends on kernel implementation details like NAPI creation on `ndo_open`.
- Study notes: the suite documents the model well: physical queues expose `lease` metadata, virtual queues generally do not; `netns-id` presence differentiates cross-namespace leases; resize failures around leased queues are explicitly covered.
