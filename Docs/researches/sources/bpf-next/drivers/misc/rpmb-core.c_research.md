# Research: sources/bpf-next/drivers/misc/rpmb-core.c

Source group: `group-002309-a42fa2687a24`
Grouped report: `Docs/researches/groups/group-002309-a42fa2687a24_research.md`

## `sources/bpf-next/drivers/misc/rpmb-core.c`
- Purpose: core RPMB class device infrastructure for registering RPMB partitions and routing frame traffic to provider backends.
- Important symbols: `rpmb_dev_get/put`, `rpmb_route_frames()`, `rpmb_dev_find_device()`, `rpmb_interface_register/unregister()`, `rpmb_dev_register/unregister()`, `rpmb_class`.
- Dependencies: generic device model, class interfaces, IDA, `struct rpmb_descr` callback `route_frames`.
- Integration role: common subsystem layer that provider drivers register into and client interfaces can discover against.
- Risks: `rpmb_route_frames()` only validates non-null/non-zero buffers, not frame-format correctness. Lifetime is fully device-model based; callers must pair `rpmb_dev_find_device()` with `rpmb_dev_put()`.
- Study notes: `dev_id` from the provider description is copied at registration time, so backend-provided identity becomes stable across provider teardown.
