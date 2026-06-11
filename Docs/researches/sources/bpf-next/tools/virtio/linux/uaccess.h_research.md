# Research: sources/bpf-next/tools/virtio/linux/uaccess.h

Source group: `group-004681-bd6eb255b0c4`
Grouped report: `Docs/researches/groups/group-004681-bd6eb255b0c4_research.md`

## `sources/bpf-next/tools/virtio/linux/uaccess.h`
Userspace emulation of `put_user`, `get_user`, `copy_from_user`, and `copy_to_user`. It depends on `READ_ONCE`/`WRITE_ONCE` and a raw `volatile_memcpy()` implementation; the obvious limitation is the lack of real user/kernel address validation.
