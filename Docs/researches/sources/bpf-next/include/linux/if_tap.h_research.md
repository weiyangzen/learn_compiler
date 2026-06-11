# Research: sources/bpf-next/include/linux/if_tap.h

Source group: `group-003764-39d37037f048`
Grouped report: `Docs/researches/groups/group-003764-39d37037f048_research.md`

## `sources/bpf-next/include/linux/if_tap.h`
- Purpose: internal TAP core definitions for queue/file/socket linkage and queue management helpers.
- Important symbols: `tap_get_socket()`, `tap_get_ptr_ring()`, `MAX_TAP_QUEUES`, `struct tap_dev`, `struct tap_queue`, and queue/device lifecycle APIs.
- Dependencies/integration: depends on sockets, `ptr_ring`, skb arrays, `net_device`, cdev, and optional `CONFIG_TAP` stubs.
- Risks: `tap_dev->taps` is RCU-protected while `queue_list` tracks all queues; callers need to respect the two-view model. Disabled-config fallbacks return `ERR_PTR(-EINVAL)`.
- Study notes: queue objects embed both `struct sock` and `struct socket`, showing TAP’s hybrid char-device/network-socket architecture.
