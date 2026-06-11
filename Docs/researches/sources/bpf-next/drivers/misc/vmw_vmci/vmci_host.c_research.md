# Research: sources/bpf-next/drivers/misc/vmw_vmci/vmci_host.c

Source group: `group-002312-bc221e0e34ec`
Grouped report: `Docs/researches/groups/group-002312-bc221e0e34ec_research.md`

## `sources/bpf-next/drivers/misc/vmw_vmci/vmci_host.c`
- Purpose: host personality character device (`/dev/vmci`) implementing userspace-facing ioctls for context management, datagrams, queue pairs, notifications, checkpoint state, and notify-flag mapping.
- Important symbols: `struct vmci_host_dev` is per-open file state; `vmci_host_open/close/poll/unlocked_ioctl` form the miscdevice interface; each ioctl is split into a focused helper like `vmci_host_do_init_context`, `vmci_host_do_send_datagram`, `vmci_host_do_recv_notifications`; `vmci_host_setup_notify` pins and maps a userspace notify byte.
- Dependencies: deeply integrated with `vmci_ctx_*`, `vmci_datagram_dispatch`, `vmci_qp_broker_*`, doorbell helpers, `vmci_call_vsock_callback`, and Linux usercopy/GUP/miscdevice APIs.
- Integration role: primary host-side control plane for VMX/userspace components to create VMCI contexts and interact with datagram/queue-pair/doorbell services.
- Risks: many ABI structs are copied to/from userspace and partially version-gated by `user_version`; notify setup pins a userspace page and stores a raw mapped byte pointer; context lifetime is tied to file lifetime, so cleanup paths must always release queue pairs and context refs.
- Study notes: `vmci_host_code_active()` is intentionally narrower than “host personality initialized” because it depends on active guest state and active users; host open alone does not create a context.
