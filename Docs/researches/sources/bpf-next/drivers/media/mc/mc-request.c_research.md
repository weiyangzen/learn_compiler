# Research: sources/bpf-next/drivers/media/mc/mc-request.c

Source group: `group-002154-a0b836355ec5`
Grouped report: `Docs/researches/groups/group-002154-a0b836355ec5_research.md`

## `sources/bpf-next/drivers/media/mc/mc-request.c`
Media request framework backing request file descriptors, request state machine, object binding/unbinding/completion, and queue/reinit ioctls. Core symbols are `enum media_request_state`, `media_request_alloc`, `media_request_ioctl_queue`, `media_request_object_bind/unbind/complete`, `media_request_manual_complete`, and `request_fops`; synchronization mixes `req_queue_mutex`, per-request spinlocks, and krefs. It integrates with drivers that implement `req_validate`/`req_queue` in `media_device->ops`; risks are state-machine misuse, object lifetime bugs, and manual-completion edge cases. Study notes: map legal state transitions first, then inspect how request objects consume references.
