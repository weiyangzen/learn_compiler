# Research: sources/bpf-next/drivers/char/ipmi/ipmi_devintf.c

Source group: `group-001084-3024d23d1645`
Grouped report: `Docs/researches/groups/group-001084-3024d23d1645_research.md`

## `sources/bpf-next/drivers/char/ipmi/ipmi_devintf.c`
Classic `/dev/ipmi*` character-device interface to the IPMI message handler, with per-open state (`ipmi_file_private`), a receive queue, fasync/poll support, a large ioctl surface, and 32-bit compat translation. Integration relies on `ipmi_create_user()`/`ipmi_destroy_user()`, the SMI watcher that creates device nodes when interfaces appear, and helpers that marshal `struct ipmi_req`/`struct ipmi_recv` across userspace. Risks/study notes: ordering is protected by a receive mutex around dequeue/copyout/requeue behavior, and any ABI work here must consider both native and `CONFIG_COMPAT` ioctl layouts.
