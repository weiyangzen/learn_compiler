# Research: sources/bpf-next/drivers/vhost/test.h

Source group: `group-003473-a6a6bf6f05f7`
Grouped report: `Docs/researches/groups/group-003473-a6a6bf6f05f7_research.md`

## `sources/bpf-next/drivers/vhost/test.h`
- Purpose: tiny UAPI-style header defining test-driver-specific ioctls.
- Important symbols/config:
  - `VHOST_TEST_RUN`: start/stop the virtio null-device test (`0` disables).
  - `VHOST_TEST_SET_BACKEND`: bind/unbind the synthetic backend.
- Dependencies/integration:
  - Uses `VHOST_VIRTIO` ioctl type space from the wider vhost ABI.
  - Consumed directly by `test.c`’s ioctl switch.
- Risks/study notes:
  - ABI surface is intentionally small; semantics are defined entirely by `test.c`.
  - Since only numeric ioctl definitions are present, compatibility expectations depend on the generic vhost ioctl conventions already in the kernel ABI.
